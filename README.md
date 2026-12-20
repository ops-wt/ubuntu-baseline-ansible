# Ubuntu Baseline (Ansible)

Lab project automating baseline hardening and basic monitoring for **Ubuntu Server 26.04.1 LTS** running in **Hyper-V**, managed from **WSL2** with **Ansible**.

## Environment

* **Control Node:** Ubuntu (WSL2 on Windows 11 Pro) with Ansible and Git
* **Managed Node:** Ubuntu Server 26.04.1 LTS on Hyper-V (Gen 2)
* **Auth:** SSH key-based authentication (`Ed25519`)

## Playbooks

1. **`hardening.yml`** — baseline security configuration (CIS-inspired):
   * Configures **UFW** (default deny incoming, allow SSH only).
   * Installs and enables **Fail2Ban** for SSH brute-force protection.
   * Enables automatic security updates via **`unattended-upgrades`**.
   * Disables direct root login (`PermitRootLogin no`) and SSH password auth (`PasswordAuthentication no`).
2. **`monitoring.yml`** — basic metrics collection:
   * Installs and starts **Prometheus Node Exporter**.
   * Opens port `9100/tcp` in UFW to expose CPU, RAM, disk, and update metrics.

## Usage

```bash
# Test connection
ansible -i inventory.ini lab_servers -m ping

# Run hardening
ansible-playbook -i inventory.ini hardening.yml -K

# Run monitoring
ansible-playbook -i inventory.ini monitoring.yml -K
