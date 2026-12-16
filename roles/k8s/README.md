# lfdt.chaguar.k8s

> Provides Kubernetes helper tasks for namespaces, image pull secrets, and pod log retrieval.

## Table of Contents <!-- omit in toc -->

- [Role Defaults](#role-defaults)
- [ansible-doc](#ansible-doc)
- [Tasks](#tasks)
  - [namespace/create](#namespacecreate)
  - [manifest/apply](#manifestapply)
  - [registry/create\_pull\_secret](#registrycreate_pull_secret)
  - [fetch\_logs](#fetch_logs)
  - [get\_namespaces](#get_namespaces)
  - [rbac/apply](#rbacapply)
  - [rbac/rm](#rbacrm)

## Role Defaults

See [`defaults/main.yaml`](defaults/main.yaml) for the generated role defaults and inline variable descriptions.

## ansible-doc

You can view the role documentation in your terminal running:

```shell
ansible-doc -t role lfdt.chaguar.k8s
```

## Tasks

### namespace/create

> Ensure a Kubernetes namespace exists

Creates or updates the named Kubernetes namespace resource in the target cluster. Uses the control-node kubeconfig and the kubernetes.core collection to apply a Namespace object named by `k8s_namespace`. Skips the task when `k8s_create_namespace` or `k8s_apply` is false.

```yaml
- name: Ensure a Kubernetes namespace exists
  vars:
    # Specifies the Kubernetes namespace targeted by the task.
    k8s_namespace: "chaguar"
    # Controls whether the namespace creation task applies the namespace resource. When `false`, the namespace creation task is skipped.
    k8s_create_namespace: true
    # Controls whether tasks read or change the cluster; when `false`, manifests are only rendered to files.
    k8s_apply: true
  ansible.builtin.include_role:
    name: lfdt.chaguar.k8s
    tasks_from: namespace/create
```

### manifest/apply

> Render a manifest to a file and apply it, or delete it

With `k8s_manifest_state=present`, renders `k8s_manifest_template` of the calling role to `k8s_manifests_dir` (or `k8s_manifests_private_dir` when `k8s_manifest_private` is true) and applies the file when `k8s_apply` is true. With `k8s_manifest_state=absent`, deletes the object by `k8s_manifest_api_version`, `k8s_manifest_kind` and `k8s_manifest_name` when `k8s_apply` is true, and removes the file; nothing is rendered, so it works when config or crypto files are gone. Callers pass the condition that enables the object as `k8s_manifest_state`, so disabling an object removes both its file and its object. Renders on the control node and reads the file from there, so it assumes `ansible_connection=local`.

```yaml
- name: Render a manifest to a file and apply it, or delete it
  vars:
    # Specifies the Kubernetes namespace targeted by the task.
    k8s_namespace: "chaguar"
    # Shared managed-host root directory for the remote log path.
    remote_node_dir: "/var/tmp/chaguar"
    # Controls whether tasks read or change the cluster; when `false`, manifests are only rendered to files.
    k8s_apply: true
    # Specifies the directory where the host's rendered manifests are written; its layout is subject to change.
    k8s_manifests_dir: "{{ remote_node_dir }}/k8s"
    # Specifies the directory where the host's rendered manifests that hold secrets are written.
    k8s_manifests_private_dir: "{{ remote_node_dir }}/k8s-secret"
    # Selects whether the manifest is rendered and applied, or its object deleted and its file removed.
    k8s_manifest_state: present
    # Specifies the template to render, absolute or relative to the calling role's templates directory; required when `k8s_manifest_state` is `present`.
    k8s_manifest_template: "k8s/service.yaml.j2"
    # Specifies the filename of the rendered manifest.
    k8s_manifest_file: "service.yaml"
    # Controls whether the manifest holds secrets and is written to `k8s_manifests_private_dir` with mode `0600`.
    k8s_manifest_private: false
    # Specifies the API version of the object, used to delete it.
    k8s_manifest_api_version: "v1"
    # Specifies the kind of the object, used to delete it.
    k8s_manifest_kind: "Service"
    # Specifies the name of the object, used to delete it.
    k8s_manifest_name: "orderer-service"
    # Controls whether applying the manifest waits for the object to be ready.
    k8s_manifest_wait: false
    # Specifies how many seconds applying the manifest waits for the object to be ready.
    k8s_manifest_wait_timeout: 120
  ansible.builtin.include_role:
    name: lfdt.chaguar.k8s
    tasks_from: manifest/apply
```

### registry/create_pull_secret

> Create a Kubernetes image pull secret

Creates or updates a `kubernetes.io/dockerconfigjson` Secret named by `k8s_image_pull_secret` in the target namespace. Renders the secret from the configured registry host, username, and password for image pulls. Requires the namespace to exist and a valid kubeconfig on the control node.

```yaml
- name: Create a Kubernetes image pull secret
  vars:
    # Specifies the Kubernetes namespace targeted by the task.
    k8s_namespace: "chaguar"
    # Specifies the Kubernetes Secret name used for image pulls.
    k8s_image_pull_secret: "regcred"
    # Specifies the container registry host recorded in the generated Docker config.
    k8s_container_registry: "icr.io"
    # Specifies the registry username stored in the generated image pull secret.
    k8s_container_registry_username: "iamapikey"
    # Specifies the registry password or token stored in the generated image pull secret. Store this value in an Ansible Vault.
    k8s_container_registry_password: "my_private_cr_password"
  ansible.builtin.include_role:
    name: lfdt.chaguar.k8s
    tasks_from: registry/create_pull_secret
```

### fetch_logs

> Fetch Kubernetes pod logs

Collects pod logs from the target namespace for pods matched by `k8s_pod_label_selectors`. Optionally narrows collection to `k8s_pod_container` when the selected pods expose multiple containers. Writes the collected logs to `k8s_remote_logs_dir`/`k8s_remote_logs_file` on the managed host and fetches them to `k8s_fetched_logs_dir`/`k8s_fetched_logs_file` on the control node. Continues even when no pod logs are returned so artifact retrieval still happens.

```yaml
- name: Fetch Kubernetes pod logs
  vars:
    # Specifies the Kubernetes namespace targeted by the task.
    k8s_namespace: "chaguar"
    # Specifies the Kubernetes label selectors used to select pods for log collection.
    k8s_pod_label_selectors:
      - "app=chaguar-orderer"
      - "component=assembler"
    # Optionally specifies the container name to query from multi-container pods. When omitted, Kubernetes uses the default container.
    k8s_pod_container: "orderer"
    # Shared managed-host root directory for the remote log path.
    remote_node_dir: "/var/tmp/chaguar"
    # Shared control-node artifact root for the fetched log directory.
    fetched_artifacts_dir: "artifacts"
    # Specifies the directory on the managed host where pod logs are written before transfer.
    k8s_remote_logs_dir: "{{ remote_node_dir }}/logs"
    # Specifies the filename used for pod logs on the managed host.
    k8s_remote_logs_file: logs.txt
    # Specifies the directory on the control node where fetched pod logs are stored.
    k8s_fetched_logs_dir: "{{ fetched_artifacts_dir }}/{{ inventory_hostname }}"
    # Specifies the filename used for the fetched log artifact on the control node.
    k8s_fetched_logs_file: logs.txt
  ansible.builtin.include_role:
    name: lfdt.chaguar.k8s
    tasks_from: fetch_logs
```

### get_namespaces

> Build Kubernetes namespace targets

Discovers unique `k8s_namespace` values from inventory host variables. Sets `k8s_namespaces`, the sorted namespace list used by consumers that need inventory-wide namespace targets.

```yaml
- name: Build Kubernetes namespace targets
  ansible.builtin.include_role:
    name: lfdt.chaguar.k8s
    tasks_from: get_namespaces
```

### rbac/apply

> Apply RBAC resources for Kubernetes service discovery

Creates or updates a ServiceAccount, ClusterRole, and ClusterRoleBinding for Kubernetes service discovery. The ClusterRole grants the read access specified by the consumer role. Resource names are controlled by `k8s_rbac_resource_name` and labels include `k8s_rbac_part_of`.

```yaml
- name: Apply RBAC resources for Kubernetes service discovery
  vars:
    # Specifies the Kubernetes namespace targeted by the task.
    k8s_namespace: "chaguar"
    # Base name used for RBAC resources (ServiceAccount, ClusterRole, ClusterRoleBinding).
    k8s_rbac_resource_name: "{{ inventory_hostname }}"
    # Value for the Kubernetes `app.kubernetes.io/part-of` label applied to RBAC resources. Must be set by the consumer role.
    k8s_rbac_part_of: "string"
    # API groups granted by the ClusterRole for Kubernetes service discovery. Must be set by the consumer role.
    k8s_rbac_clusterrole_api_groups:
      - ""
    # Resources granted by the ClusterRole for Kubernetes service discovery. Must be set by the consumer role.
    k8s_rbac_clusterrole_resources:
      - "pods"
      - "nodes"
      - "nodes/metrics"
      - "services"
      - "endpoints"
    # Verbs granted by the ClusterRole for Kubernetes service discovery. Must be set by the consumer role.
    k8s_rbac_clusterrole_verbs:
      - "get"
      - "list"
      - "watch"
  ansible.builtin.include_role:
    name: lfdt.chaguar.k8s
    tasks_from: rbac/apply
```

### rbac/rm

> Remove RBAC resources for Kubernetes service discovery

Deletes the ClusterRoleBinding, ClusterRole, and ServiceAccount previously created by `rbac/apply`. Targets resources by `k8s_rbac_resource_name` in `k8s_namespace`.

```yaml
- name: Remove RBAC resources for Kubernetes service discovery
  vars:
    # Specifies the Kubernetes namespace targeted by the task.
    k8s_namespace: "chaguar"
    # Base name used for RBAC resources (ServiceAccount, ClusterRole, ClusterRoleBinding).
    k8s_rbac_resource_name: "{{ inventory_hostname }}"
  ansible.builtin.include_role:
    name: lfdt.chaguar.k8s
    tasks_from: rbac/rm
```
