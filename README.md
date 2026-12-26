# k8s-ansible-config
EKS worker configuration (dynamic inventory: tag `AnsibleRole=eks-worker`).

| Role | Work |
|---|---|
| node-setup | SSH + kernel hardening, containerd check |
| node-exporter | Node Exporter systemd service |
| prometheus-config | `generated/scrape-values.yaml` created |
| alertmanager-config | Slack webhook Secret created |

Run via Linux/WSL:
```bash
ansible-galaxy collection install -r requirements.yml
pip install boto3 kubernetes
export SLACK_WEBHOOK_URL=...
ansible-inventory --graph
ansible-playbook site.yml --private-key ~/.ssh/<key>.pem
```
