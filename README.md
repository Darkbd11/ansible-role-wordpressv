# ansible-role-wordpress

```yaml
- name: Déploiement WordPress
  hosts: all
  become: true
  roles:
    - role: ansible-role-wordpress
      vars:
        wp_db_password: "MonMotDePasse123!"
        wp_admin_password: "Admin123!"
        wp_site_title: "Mon Site WordPress"
```

## Utilisation

```bash
# Lancer le playbook
ansible-playbook playbooks/wordpress.yaml

# Sur Ubuntu uniquement
ansible-playbook playbooks/wordpress.yaml --limit ubuntu

# Sur Rocky uniquement
ansible-playbook playbooks/wordpress.yaml --limit rocky
```
