# Provisioning

## Inventory

The inventory (`inventory/inventory.yml`) defines the RKE2 cluster nodes:

| Host | Group / role | IP |
|---|---|---|
| `rke2-cp-01` | `control_planes` (RKE2 server) | `192.168.122.10` |
| `rke2-worker-01` | `workers` (RKE2 agent) | `192.168.122.11` |
| `rke2-worker-02` | `workers` (RKE2 agent) | `192.168.122.12` |

Group variables (`inventory/group_vars/all.yml`) set the cluster globals: `cluster_name: astrolumina`, `deployment_environment: production`, node hostnames/IPs, `/etc/hosts` entries, and the air-gap layout. RKE2 specifics:

| Variable | Value |
|---|---|
| `rke2_version` | `v1.36.0+rke2r1` |
| `rke2_arch` | `amd64` |
| `rke2_api_port` | `6443` (agents join the server over `9345`) |
| `artifacts_local_path` | `<playbook_dir>/../rke2-artifacts` |
| `artifacts_remote_path` | `/opt/rke2-artifacts` |
| `rke2_config_dir` | `/etc/rancher/rke2` |
| `rke2_data_dir` | `/var/lib/rancher/rke2` |
| `rke2_kubeconfig_path` | `/etc/rancher/rke2/rke2.yaml` |

> The cluster join token (`rke2_token`) is defined in `inventory/group_vars/all.yml`. It is a secret-grade value: per the repo's own best practices it should be moved to Ansible Vault instead of plain `all.yml`.

## Air-gap artifacts

`scripts/download-artifacts.sh` runs on any internet-connected machine and fetches the install artifacts `rke2.linux-amd64.tar.gz`, `rke2-images.linux-amd64.tar.zst` and `sha256sum-amd64.txt` (plus `install.sh` via the installer) into `./rke2-artifacts` by default; overridable with `RKE2_VERSION`, `ARCH` and `OUTPUT_DIR`. It retries each file 3 times and skips files that already exist. The `prerequisites` role then copies these artifacts to `/opt/rke2-artifacts` on every node.

## Roles

| Role | Runs on | What it does |
|---|---|---|
| `prerequisites` | all hosts | Disable swap (runtime + fstab), stop firewalld/ufw (ignore if absent), set hostname from `hostname_override`, write the `/etc/hosts` entries, create the RKE2/artifact directories, copy the air-gap artifacts |
| `rke2_server` | `control_planes` | Install RKE2 server from the local artifact path (`INSTALL_RKE2_ARTIFACT_PATH`, `INSTALL_RKE2_TYPE=server`, pinned `INSTALL_RKE2_VERSION`), write `config.yaml` (`write-kubeconfig-mode: "0644"`, token, `tls-san` for node IP + hostname, `node-ip`, `node-name`), enable/start `rke2-server`, wait for the API port (5 min), manage `.bashrc` helpers (`KUBECONFIG`, `PATH`, `crictl`, `etcdctl`) for root and `ubuntu`, wait for the node Ready (retries 60 × 10s), verify nodes/system pods/crictl containers and etcd members + endpoint health, restart via handler on config changes |
| `rke2_agent` | `workers` (`serial: 1`) | Install the agent (pinned version), write `config.yaml` (`server: https://<CP IP>:9345`, token, `node-ip`, `node-name`), enable/start `rke2-agent`, verify Ready from the control plane (retries 20 × 15s), label the node `node-role.kubernetes.io/worker=worker`, then verify nodes/pods/crictl/etcd (all delegated to the control plane) |
| `display_variable` | any | Demo/debug task set used by the connectivity playbook |

## The full bring-up playbook

`playbooks/full_rke2_config.yml`, in order: wait for connection + `cloud-init status: done`, display node facts (tag `display_variables`, always), then:

```bash
ansible-playbook playbooks/full_rke2_config.yml --tags prerequisites  # all hosts
ansible-playbook playbooks/full_rke2_config.yml --tags server        # control plane
ansible-playbook playbooks/full_rke2_config.yml --tags agent         # workers, serial: 1
```

Workers are installed **one at a time** (`serial: 1`) so each joins and reaches Ready before the next starts. Agents never run before the server role (playbook play ordering enforces this). Re-running is idempotent: the install tasks are guarded by `stat /usr/local/bin/rke2`.

```mermaid
flowchart TD
    DL["download-artifacts.sh<br/>(internet machine)"] --> PREREQ["prerequisites role<br/>swap off, hosts, dirs, artifacts"]
    PREREQ --> CP["rke2_server on rke2-cp-01<br/>server config.yaml + rke2-server service"]
    CP --> W1["rke2_agent on rke2-worker-01<br/>config: server :9345 + token"]
    W1 -->|"wait Ready"| W2["rke2_agent on rke2-worker-02"]
    W2 --> RDY["kubectl get nodes → all Ready"]
```

## Bring-up pipeline (CI)

`.github/workflows/ansible-ci.yml` gates changes to `playbooks/`, `roles/`, `inventory/`, `ansible.cfg` and `scripts/`: `yamllint -s .`, `ansible-lint --force-color --offline` (lint config in `.ansible-lint`), inventory validation + `--syntax-check` + `--list-tasks` for both playbooks, ShellCheck over `scripts/`, and Gitleaks v8.30.1 full-history. All actions are SHA-pinned.
