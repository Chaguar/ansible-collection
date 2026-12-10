# lfdt.chaguar.pyroscope

> Ansible role to deploy and configure Pyroscope, a continuous profiling aggregation system.

## Table of Contents <!-- omit in toc -->

- [Role Defaults](#role-defaults)
- [ansible-doc](#ansible-doc)
- [Tasks](#tasks)
  - [start](#start)
  - [stop](#stop)
  - [teardown](#teardown)
  - [wipe](#wipe)
  - [container/start](#containerstart)
  - [container/stop](#containerstop)
  - [container/rm](#containerrm)
  - [data/rm](#datarm)
  - [config/transfer](#configtransfer)
  - [config/rm](#configrm)
  - [k8s/start](#k8sstart)
  - [k8s/rm](#k8srm)
  - [k8s/config/transfer](#k8sconfigtransfer)
  - [k8s/config/rm](#k8sconfigrm)
  - [k8s/data/rm](#k8sdatarm)
  - [openshift/start](#openshiftstart)
  - [openshift/rm](#openshiftrm)

## Role Defaults

See [`defaults/main.yaml`](defaults/main.yaml) for the generated role defaults and inline variable descriptions.

## ansible-doc

You can view the role documentation in your terminal running:

```shell
ansible-doc -t role lfdt.chaguar.pyroscope
```

## Tasks

### start

> Start Pyroscope

Dispatches to container/start, k8s/start, or openshift/start based on deployment mode flags.

```yaml
- name: Start Pyroscope
  vars:
    # Deploy Pyroscope as a local container. Automatically true when neither pyroscope_use_k8s nor pyroscope_use_openshift is set.
    pyroscope_use_container: "{{ (not pyroscope_use_k8s) and (not pyroscope_use_openshift) }}"
    # Deploy Pyroscope on Kubernetes.
    pyroscope_use_k8s: false
    # Deploy Pyroscope on OpenShift.
    pyroscope_use_openshift: false
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: start
```

### stop

> Stop Pyroscope

Stops the Pyroscope container. No-op for Kubernetes/OpenShift deployments.

```yaml
- name: Stop Pyroscope
  vars:
    # Deploy Pyroscope as a local container. Automatically true when neither pyroscope_use_k8s nor pyroscope_use_openshift is set.
    pyroscope_use_container: "{{ (not pyroscope_use_k8s) and (not pyroscope_use_openshift) }}"
    # Deploy Pyroscope on Kubernetes.
    pyroscope_use_k8s: false
    # Deploy Pyroscope on OpenShift.
    pyroscope_use_openshift: false
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: stop
```

### teardown

> Teardown Pyroscope

Removes the Pyroscope container, Kubernetes/OpenShift workload, and data directory.

```yaml
- name: Teardown Pyroscope
  vars:
    # Deploy Pyroscope as a local container. Automatically true when neither pyroscope_use_k8s nor pyroscope_use_openshift is set.
    pyroscope_use_container: "{{ (not pyroscope_use_k8s) and (not pyroscope_use_openshift) }}"
    # Deploy Pyroscope on Kubernetes.
    pyroscope_use_k8s: false
    # Deploy Pyroscope on OpenShift.
    pyroscope_use_openshift: false
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: teardown
```

### wipe

> Wipe Pyroscope configuration

Removes the Pyroscope configuration directory. Intended to be called explicitly, not as part of routine teardown.

```yaml
- name: Wipe Pyroscope configuration
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: wipe
```

### container/start

> Start Pyroscope container

Creates the Pyroscope data directory and starts the Pyroscope container via lfdt.chaguar.container.

```yaml
- name: Start Pyroscope container
  vars:
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Sets the Grafana Pyroscope image registry endpoint.
    pyroscope_registry_endpoint: "{{ lookup('env', 'PYROSCOPE_REGISTRY_ENDPOINT') or 'docker.io/grafana' }}"
    # Sets the Grafana Pyroscope image name.
    pyroscope_image_name: pyroscope
    # Sets the Grafana Pyroscope image tag.
    pyroscope_image_tag: 2.4.0
    # Sets the Grafana Pyroscope image reference.
    pyroscope_image: "{{ pyroscope_registry_endpoint }}/{{ pyroscope_image_name }}:{{ pyroscope_image_tag }}"
    # Port Pyroscope listens on.
    pyroscope_port: 4040
    # Directory for Pyroscope configuration files on the remote host.
    pyroscope_remote_config_dir: "{{ remote_deploy_dir }}/pyroscope/config"
    # Directory for Pyroscope configuration files within the container.
    pyroscope_container_config_dir: /etc/pyroscope
    # Directory for Pyroscope data on the remote host.
    pyroscope_remote_data_dir: "{{ remote_deploy_dir }}/pyroscope/data"
    # Directory for Pyroscope data and state files within the container.
    pyroscope_container_data_dir: /data
    # Base deployment root directory on the remote host under which per-component config/data directories are created.
    remote_deploy_dir: "/var/lfdt/chaguar"
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: container/start
```

### container/stop

> Stop Pyroscope container

Stops the Pyroscope container via lfdt.chaguar.container.

```yaml
- name: Stop Pyroscope container
  vars:
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Deploy Pyroscope as a local container. Automatically true when neither pyroscope_use_k8s nor pyroscope_use_openshift is set.
    pyroscope_use_container: "{{ (not pyroscope_use_k8s) and (not pyroscope_use_openshift) }}"
    # Deploy Pyroscope on Kubernetes.
    pyroscope_use_k8s: false
    # Deploy Pyroscope on OpenShift.
    pyroscope_use_openshift: false
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: container/stop
```

### container/rm

> Remove Pyroscope container

Removes the Pyroscope container via lfdt.chaguar.container.

```yaml
- name: Remove Pyroscope container
  vars:
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Deploy Pyroscope as a local container. Automatically true when neither pyroscope_use_k8s nor pyroscope_use_openshift is set.
    pyroscope_use_container: "{{ (not pyroscope_use_k8s) and (not pyroscope_use_openshift) }}"
    # Deploy Pyroscope on Kubernetes.
    pyroscope_use_k8s: false
    # Deploy Pyroscope on OpenShift.
    pyroscope_use_openshift: false
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: container/rm
```

### data/rm

> Remove Pyroscope data

Deletes the Pyroscope data directory from the remote host and, in Kubernetes/OpenShift mode, the Pyroscope PersistentVolumeClaim.

```yaml
- name: Remove Pyroscope data
  vars:
    # Directory for Pyroscope data on the remote host.
    pyroscope_remote_data_dir: "{{ remote_deploy_dir }}/pyroscope/data"
    # Deploy Pyroscope on Kubernetes.
    pyroscope_use_k8s: false
    # Deploy Pyroscope on OpenShift.
    pyroscope_use_openshift: false
    # Base deployment root directory on the remote host under which per-component config/data directories are created.
    remote_deploy_dir: "/var/lfdt/chaguar"
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: data/rm
```

### config/transfer

> Transfer Pyroscope configuration

Renders and uploads the Pyroscope config file to the remote host. Applies the Kubernetes ConfigMap when Kubernetes/OpenShift mode is enabled.

```yaml
- name: Transfer Pyroscope configuration
  vars:
    # Base deployment root directory on the remote host under which per-component config/data directories are created.
    remote_deploy_dir: "/var/lfdt/chaguar"
    # Directory for Pyroscope configuration files on the remote host.
    pyroscope_remote_config_dir: "{{ remote_deploy_dir }}/pyroscope/config"
    # Directory for Pyroscope data and state files within the container.
    pyroscope_container_data_dir: /data
    # Port Pyroscope listens on.
    pyroscope_port: 4040
    # Deploy Pyroscope on Kubernetes.
    pyroscope_use_k8s: false
    # Deploy Pyroscope on OpenShift.
    pyroscope_use_openshift: false
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: config/transfer
```

### config/rm

> Remove Pyroscope configuration

Deletes the Pyroscope configuration directory from the remote host and, in Kubernetes/OpenShift mode, the Pyroscope ConfigMap.

```yaml
- name: Remove Pyroscope configuration
  vars:
    # Directory for Pyroscope configuration files on the remote host.
    pyroscope_remote_config_dir: "{{ remote_deploy_dir }}/pyroscope/config"
    # Deploy Pyroscope on Kubernetes.
    pyroscope_use_k8s: false
    # Deploy Pyroscope on OpenShift.
    pyroscope_use_openshift: false
    # Base deployment root directory on the remote host under which per-component config/data directories are created.
    remote_deploy_dir: "/var/lfdt/chaguar"
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: config/rm
```

### k8s/start

> Deploy Pyroscope on Kubernetes

Applies the ConfigMap, a headless Service, and a StatefulSet (with a PVC via volumeClaimTemplates) for Pyroscope on Kubernetes. Uses the shared `k8s_namespace` inventory variable for the target namespace.

```yaml
- name: Deploy Pyroscope on Kubernetes
  vars:
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Sets the Grafana Pyroscope image registry endpoint.
    pyroscope_registry_endpoint: "{{ lookup('env', 'PYROSCOPE_REGISTRY_ENDPOINT') or 'docker.io/grafana' }}"
    # Sets the Grafana Pyroscope image name.
    pyroscope_image_name: pyroscope
    # Sets the Grafana Pyroscope image tag.
    pyroscope_image_tag: 2.4.0
    # Sets the Grafana Pyroscope image reference.
    pyroscope_image: "{{ pyroscope_registry_endpoint }}/{{ pyroscope_image_name }}:{{ pyroscope_image_tag }}"
    # Port Pyroscope listens on.
    pyroscope_port: 4040
    # Base Kubernetes resource name used for the Pyroscope StatefulSet and Services.
    pyroscope_k8s_resource_name: "{{ pyroscope_container_name }}"
    # Value for the Kubernetes `app.kubernetes.io/part-of` label applied to Pyroscope resources.
    pyroscope_k8s_part_of: monitoring
    # Kubernetes NodePort value used by the external Pyroscope HTTP Service port. Defining this variable enables the NodePort Service.
    pyroscope_k8s_node_port: 32040
    # Set to `true` to create a LoadBalancer Service entry that exposes the Pyroscope HTTP port externally.
    pyroscope_k8s_loadbalancer_expose_port: false
    # Directory for Pyroscope configuration files within the container.
    pyroscope_container_config_dir: /etc/pyroscope
    # Directory for Pyroscope data and state files within the container.
    pyroscope_container_data_dir: /data
    # Seconds to wait for the Pyroscope StatefulSet to become ready on Kubernetes/OpenShift.
    pyroscope_k8s_wait_timeout: 120
    # Filesystem group used by the Pyroscope pod security context for writable mounted volumes.
    pyroscope_k8s_fs_group: 10001
    # UID the Pyroscope container runs as. Defaults to `0` (root). On OpenShift, set to a UID within the namespace's allowed range so the pod satisfies the default `restricted-v2` SCC.
    pyroscope_k8s_run_as_user: 0
    # Requested storage size for the Pyroscope StatefulSet's volumeClaimTemplate on Kubernetes/OpenShift.
    pyroscope_pvc_size: 50Gi
    # StorageClass name for the Pyroscope volumeClaimTemplate. Leave empty to use the cluster default.
    pyroscope_storage_class: ""
    # Target Kubernetes/OpenShift namespace for this host's resources.
    k8s_namespace: "chaguar-observability"
    # Name of the image pull secret to attach to the Pyroscope Kubernetes StatefulSet.
    k8s_image_pull_secret: "pyroscope-registry-secret"
    # Readiness probe initial delay for the Pyroscope StatefulSet. Defaults to 30 when omitted.
    k8s_readiness_probe_initial_delay_seconds: 30
    # Readiness probe period for the Pyroscope StatefulSet. Defaults to 10 when omitted.
    k8s_readiness_probe_period_seconds: 10
    # Liveness probe initial delay for the Pyroscope StatefulSet. Defaults to 60 when omitted.
    k8s_liveness_probe_initial_delay_seconds: 60
    # Liveness probe period for the Pyroscope StatefulSet. Defaults to 30 when omitted.
    k8s_liveness_probe_period_seconds: 30
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: k8s/start
```

### k8s/rm

> Remove Pyroscope Kubernetes workload

Deletes the Pyroscope StatefulSet and Service from Kubernetes. Does not delete the ConfigMap or PersistentVolumeClaim; see `k8s/config/rm` and `k8s/data/rm`. Uses the shared `k8s_namespace` inventory variable for the target namespace.

```yaml
- name: Remove Pyroscope Kubernetes workload
  vars:
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Base Kubernetes resource name used for the Pyroscope StatefulSet and Services.
    pyroscope_k8s_resource_name: "{{ pyroscope_container_name }}"
    # Kubernetes NodePort value used by the external Pyroscope HTTP Service port. Defining this variable enables the NodePort Service.
    pyroscope_k8s_node_port: 32040
    # Set to `true` to create a LoadBalancer Service entry that exposes the Pyroscope HTTP port externally.
    pyroscope_k8s_loadbalancer_expose_port: false
    # Target Kubernetes/OpenShift namespace for this host's resources.
    k8s_namespace: "chaguar-observability"
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: k8s/rm
```

### k8s/config/transfer

> Apply Pyroscope ConfigMap

Applies the Pyroscope ConfigMap on Kubernetes/OpenShift.

```yaml
- name: Apply Pyroscope ConfigMap
  vars:
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Base Kubernetes resource name used for the Pyroscope StatefulSet and Services.
    pyroscope_k8s_resource_name: "{{ pyroscope_container_name }}"
    # Value for the Kubernetes `app.kubernetes.io/part-of` label applied to Pyroscope resources.
    pyroscope_k8s_part_of: monitoring
    # Directory for Pyroscope configuration files on the remote host.
    pyroscope_remote_config_dir: "{{ remote_deploy_dir }}/pyroscope/config"
    # Base deployment root directory on the remote host under which per-component config/data directories are created.
    remote_deploy_dir: "/var/lfdt/chaguar"
    # Target Kubernetes/OpenShift namespace for this host's resources.
    k8s_namespace: "chaguar-observability"
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: k8s/config/transfer
```

### k8s/config/rm

> Remove Pyroscope ConfigMap

Deletes the Pyroscope ConfigMap from Kubernetes/OpenShift.

```yaml
- name: Remove Pyroscope ConfigMap
  vars:
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Base Kubernetes resource name used for the Pyroscope StatefulSet and Services.
    pyroscope_k8s_resource_name: "{{ pyroscope_container_name }}"
    # Target Kubernetes/OpenShift namespace for this host's resources.
    k8s_namespace: "chaguar-observability"
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: k8s/config/rm
```

### k8s/data/rm

> Remove Pyroscope PersistentVolumeClaim

Deletes the Pyroscope PersistentVolumeClaim from Kubernetes/OpenShift.

```yaml
- name: Remove Pyroscope PersistentVolumeClaim
  vars:
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Base Kubernetes resource name used for the Pyroscope StatefulSet and Services.
    pyroscope_k8s_resource_name: "{{ pyroscope_container_name }}"
    # Target Kubernetes/OpenShift namespace for this host's resources.
    k8s_namespace: "chaguar-observability"
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: k8s/data/rm
```

### openshift/start

> Deploy Pyroscope on OpenShift

Delegates to k8s/start against an OpenShift-authenticated client context. Optionally exposes Pyroscope's HTTP endpoint via an OpenShift Route when `pyroscope_openshift_route` is set. Uses the shared `k8s_namespace` inventory variable for the target namespace.

```yaml
- name: Deploy Pyroscope on OpenShift
  vars:
    # Hostname for the OpenShift Route exposing Pyroscope's HTTP endpoint. When omitted, no Route is created.
    pyroscope_openshift_route: "pyroscope.apps.example.com"
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Base Kubernetes resource name used for the Pyroscope StatefulSet and Services.
    pyroscope_k8s_resource_name: "{{ pyroscope_container_name }}"
    # Value for the Kubernetes `app.kubernetes.io/part-of` label applied to Pyroscope resources.
    pyroscope_k8s_part_of: monitoring
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: openshift/start
```

### openshift/rm

> Remove Pyroscope OpenShift workload

Deletes the Pyroscope OpenShift Route (if configured), then delegates to k8s/rm. Uses the shared `k8s_namespace` inventory variable for the target namespace.

```yaml
- name: Remove Pyroscope OpenShift workload
  vars:
    # Hostname for the OpenShift Route exposing Pyroscope's HTTP endpoint. When omitted, no Route is created.
    pyroscope_openshift_route: "pyroscope.apps.example.com"
    # Name of the Pyroscope container.
    pyroscope_container_name: pyroscope
    # Base Kubernetes resource name used for the Pyroscope StatefulSet and Services.
    pyroscope_k8s_resource_name: "{{ pyroscope_container_name }}"
  ansible.builtin.include_role:
    name: lfdt.chaguar.pyroscope
    tasks_from: openshift/rm
```
