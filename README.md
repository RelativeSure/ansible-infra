# ansible-infra

Bootstrap Ansible repo with a minimal layout to start developing infrastructure automation.

## Quick start (uv)

```bash
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

## Run the example playbook

```bash
ansible-playbook playbooks/server.yml
```

## Usage

```bash
# 1) Add hosts to inventory/hosts.ini
# 2) Optionally add vars in group_vars/ or host_vars/

# Run with default inventory from ansible.cfg
ansible-playbook playbooks/server.yml

# Or specify inventory explicitly
ansible-playbook -i inventory/hosts.ini playbooks/server.yml

# Dry-run and show changes
ansible-playbook -C -D playbooks/server.yml
```

## Linting (optional)

```bash
ansible-lint playbooks/server.yml
yamllint .
```

## Install collections (optional)

```bash
ansible-galaxy collection install -r collections.yml -p collections
```
