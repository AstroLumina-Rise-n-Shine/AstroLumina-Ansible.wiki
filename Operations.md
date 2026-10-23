# Operations

## Configuration (`ansible.cfg`)

- Inventory: `inventory/inventory.yml`; roles path: `roles`.
- SSH key-based auth as user `ubuntu` with key `~/.ssh/id_rsa`, `host_key_checking = False`, ControlMaster (`ControlPersist=60s`).
- Privilege escalation: `become = True` (sudo), `become_user = root`.
- Facts: `gathering = smart` with memory fact caching.
- Output: YAML stdout callback.

## Running playbooks

```bash
# Full cluster configuration
ansible-playbook playbooks/full_rke2_config.yml

# Selective execution by tag
ansible-playbook playbooks/full_rke2_config.yml --tags display_variables
ansible-playbook playbooks/full_rke2_config.yml --tags prerequisites
ansible-playbook playbooks/full_rke2_config.yml --tags server
ansible-playbook playbooks/full_rke2_config.yml --tags agent

# Connectivity / variable check
ansible-playbook playbooks/check_connectivity.yml

# Dry-run
ansible-playbook playbooks/full_rke2_config.yml --check
```

## Inventory validation

```bash
ansible-inventory --list
ansible-inventory --graph
```

## Validation and testing

```bash
# Syntax check
ansible-playbook --syntax-check playbooks/full_rke2_config.yml
ansible-playbook --syntax-check playbooks/check_connectivity.yml

# Lint (config in .ansible-lint; CI runs it offline)
ansible-lint --force-color --offline
```

CI (`ansible-ci.yml`) additionally installs Ansible and runs `pip install "ansible>=2.14" ansible-lint`, checks plays parse with `--list-tasks`, runs ShellCheck on `scripts/`, and scans history with Gitleaks.

## Best practices

1. Never commit secrets — use Ansible Vault or environment variables.
2. Use idempotent tasks — playbooks must be safe to run multiple times.
3. Tag tasks for selective execution (as `full_rke2_config.yml` does).
4. Document roles — include a README in each role.
5. Commit changes incrementally.

## Post-provisioning

After a successful run, the kubeconfig lives at `/etc/rancher/rke2/rke2.yaml` and kubectl at `/var/lib/rancher/rke2/bin`:

```bash
export KUBECONFIG="/etc/rancher/rke2/rke2.yaml"
export PATH="/var/lib/rancher/rke2/bin:$PATH"
kubectl get nodes
```

From here, continue in the consuming repos: [Kubernetes](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes) manifests, [ArgoCD bootstrap](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-ArgoCD/wiki/Bootstrap), and the [Monitoring stack](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Monitoring/wiki).
