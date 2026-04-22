# ansible-role-wordpress

Rôle Ansible pour déployer automatiquement **WordPress** avec **MariaDB** sur des serveurs **Ubuntu** et **Rocky Linux**, y compris dans des environnements conteneurisés (sans systemd).

## Prérequis

- Ansible >= 2.12
- Accès root ou sudo sur les cibles
- Connexion SSH vers les machines cibles

## Distributions supportées

| Distribution     | Version              |
|------------------|----------------------|
| Ubuntu           | 20.04, 22.04, 24.04 |
| Debian           | 11, 12               |
| Rocky Linux / EL | 8, 9                 |

## Structure du rôle

```
ansible-role-wordpress/
├── defaults/
│   └── main.yaml          # Variables surchargeables
├── vars/
│   └── main.yaml          # Variables internes (listes de paquets)
├── tasks/
│   ├── main.yaml          # Orchestration
│   ├── debian.yaml        # Ubuntu : apt, apache2, mariadb
│   ├── redhat.yaml        # Rocky  : dnf, httpd, mariadb
│   ├── mariadb.yaml       # Création BDD + utilisateur
│   ├── wordpress.yaml     # Téléchargement + configuration WP
│   └── apache.yaml        # Déploiement vhost (Jinja2)
├── handlers/
│   └── main.yaml          # Redémarrage Apache/httpd
├── templates/
│   ├── wp-config.php.j2   # Configuration WordPress (Jinja2)
│   └── wordpress.conf.j2  # VirtualHost Apache/httpd (Jinja2)
└── meta/
    └── main.yaml          # Métadonnées Ansible Galaxy
```

## Variables

### Variables par défaut (`defaults/main.yaml`)

| Variable              | Valeur par défaut                          | Description                        |
|-----------------------|--------------------------------------------|------------------------------------|
| `wp_version`          | `6.5.5`                                    | Version de WordPress               |
| `wp_install_dir`      | `/var/www/html/wordpress`                  | Répertoire d'installation          |
| `wp_db_name`          | `wordpress`                                | Nom de la base de données          |
| `wp_db_user`          | `wp_user`                                  | Utilisateur MariaDB                |
| `wp_db_password`      | `Wp@ssw0rd!`                               | Mot de passe MariaDB               |
| `wp_db_host`          | `localhost`                                | Hôte MariaDB                       |
| `wp_site_url`         | `http://{{ ansible_default_ipv4.address }}`| URL du site WordPress              |
| `wp_site_title`       | `Mon WordPress Ansible`                    | Titre du site                      |
| `wp_admin_user`       | `admin`                                    | Administrateur WordPress           |
| `wp_admin_password`   | `Admin@ssw0rd!`                            | Mot de passe administrateur        |
| `wp_admin_email`      | `admin@example.com`                        | Email administrateur               |
| `wp_http_port`        | `80`                                       | Port HTTP                          |
| `wp_server_name`      | `{{ ansible_default_ipv4.address }}`       | ServerName Apache                  |

### Variables internes (`vars/main.yaml`)

- `wp_packages_debian` : liste des paquets pour Ubuntu/Debian
- `wp_packages_redhat` : liste des paquets pour Rocky Linux/RHEL

## Exemple de Playbook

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

## Concepts Ansible utilisés

| Concept        | Où                                         |
|----------------|--------------------------------------------|
| `vars`         | `defaults/main.yaml`, `vars/main.yaml`     |
| `loop`         | `tasks/debian.yaml`, `tasks/redhat.yaml`   |
| `when`         | `tasks/wordpress.yaml`, `tasks/apache.yaml`|
| `handlers`     | `handlers/main.yaml` (avec `listen`)       |
| `template`     | `wordpress.conf.j2`, `wp-config.php.j2`    |
| `include_tasks`| `tasks/main.yaml`                          |
| `set_fact`     | `tasks/debian.yaml`, `tasks/redhat.yaml`   |
| `notify`       | `tasks/apache.yaml`                        |

## Idempotence

- Installation paquets : `state: present` (apt/dnf natif)
- MariaDB : `CREATE DATABASE IF NOT EXISTS` / `CREATE USER IF NOT EXISTS`
- WordPress : vérification via `stat` si wp-login.php existe
- Templates : ré-appliqués seulement si contenu change

## Licence

MIT

## Auteur

**Darkbd11** — Rôle créé dans le cadre d'un TP DevOps Ansible
