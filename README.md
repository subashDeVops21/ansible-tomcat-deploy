# Ansible: Java App on Tomcat behind Apache HTTPD

Installs OpenJDK and Apache Tomcat, puts Apache HTTP Server in front with SSL, and deploys a WAR file pulled from Nexus. Deploys are rolling (one server at a time) and roll back automatically if the health check fails.

```
Client ──HTTPS──► Apache HTTPD (vhost + SSL) ──AJP/HTTP──► Tomcat :8080 ──► app.war
```

## Roles

| Role | Job |
|---|---|
| `java` | OpenJDK 17 |
| `tomcat` | Tomcat user, install from the official tarball, systemd unit, JVM options |
| `apache_proxy` | httpd / apache2 with a virtual host, SSL certificate and reverse proxy |
| `app_deploy` | downloads the WAR from Nexus, keeps the previous version, health check, rollback |

## Usage

```bash
# first-time setup
ansible-playbook -i hosts.ini setup.yml

# deploy a version
ansible-playbook -i hosts.ini deploy.yml -e app_version=1.4.2
```

Nexus credentials come from Ansible Vault (`group_vars/vault.yml`, not committed).
