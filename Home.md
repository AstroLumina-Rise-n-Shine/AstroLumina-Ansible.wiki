# AstroLumina Ansible Wiki

Ansible automation for provisioning the AstroLumina RKE2 Kubernetes cluster: an air-gapped RKE2 install (version `v1.36.0+rke2r1`, `amd64`) onto a small lab cluster — one control plane and two workers on the `192.168.122.0/24` network — with idempotent roles for prerequisites, RKE2 servers and RKE2 agents. The cluster this produces is consumed by the [Kubernetes](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes), [Helm](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Helm), [ArgoCD](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-ArgoCD/wiki) and [Monitoring](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Monitoring/wiki) repos.

## Pages

| Page | Purpose |
|---|---|
| [Provisioning](Provisioning) | Inventory, variables, roles, and the full cluster bring-up playbook |
| [Operations](Operations) | Running playbooks, validation, lint/CI, best practices |

## Repository layout

```text
AstroLumina-Ansible/
├── ansible.cfg           # Ansible configuration
├── inventory/
│   ├── inventory.yml     # Host definitions
│   ├── group_vars/       # all.yml, control_planes.yml, workers.yml
│   └── host_vars/        # rke2-cp-01.yml, rke2-worker-0{1,2}.yml
├── playbooks/
│   ├── check_connectivity.yml
│   └── full_rke2_config.yml
├── roles/
│   ├── display_variable/
│   ├── prerequisites/
│   ├── rke2_server/
│   └── rke2_agent/
└── scripts/
    └── download-artifacts.sh   # RKE2 airgap artifact downloader
```

## Requirements

- **Ansible**: 2.14+
- **Python**: 3.10+
- **SSH access**: key-based authentication to target hosts

## Quick verification

```bash
ansible-inventory --list    # all hosts
ansible-inventory --graph   # group visualization
```
