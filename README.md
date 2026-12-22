# Ansible: Java App on Tomcat behind Apache HTTPD

![Ansible](https://img.shields.io/badge/Ansible-roles-red) ![Tomcat](https://img.shields.io/badge/Tomcat-10.1-orange)

In my earlier role I deployed Java WAR files to Tomcat servers behind Apache by hand: copy the WAR, watch the logs, and copy the old one back if it broke. I wrote these roles to do the same steps the same way every time, one server at a time, with an automatic rollback when the health check fails.

## Flow

Request path:

```mermaid
flowchart LR
    A["Client"] -->|"HTTPS 443"| B["Apache HTTPD vhost + SSL"]
    B -->|"HTTP 127.0.0.1:8080"| C["Tomcat"]
    C --> D["inventory.war"]
```

Deploy flow for each host (`serial: 1`):

```mermaid
flowchart TD
    A["deploy.yml -e app_version=X"] --> B["Download WAR from Nexus"]
    B --> C["Back up current WAR as previous.war"]
    C --> D["Copy new WAR to webapps"]
    D --> E{"Health check 200?"}
    E -->|"yes"| F["Keep last 5 releases, next host"]
    E -->|"no after 12 tries"| G["Copy previous.war back"]
    G --> H["Fail and stop the play"]
```

## What's inside

```
hosts.ini               # [tomcat] group: app01, app02
group_vars/all.yml      # Tomcat version, JVM heap, app name and context, SSL paths, Nexus URL
group_vars/vault.yml    # nexus_user / nexus_password (ansible-vault, not committed)
setup.yml               # first-time setup: java, tomcat, apache_proxy
deploy.yml              # rolling deploy with app_deploy, serial: 1
roles/
  java/          # OpenJDK 17 headless
  tomcat/        # tomcat system user, tarball from archive.apache.org, /opt/tomcat symlink,
                 # removes default webapps, setenv.sh (heap + G1GC), systemd unit
  apache_proxy/  # httpd + mod_ssl or apache2, HTTP to HTTPS redirect, TLS 1.2/1.3,
                 # HSTS header, ProxyPass to Tomcat, SELinux boolean on RHEL
  app_deploy/    # Nexus download, backup, deploy, health check, rollback, release cleanup
```

## How to run

Prerequisites:
- Ansible with the `community.general` and `ansible.posix` collections
- SSH + sudo on the servers in `hosts.ini`
- SSL certificate and key already on the servers at `ssl_cert_path` and `ssl_key_path`
- The app must expose `<app_context>/health` and return 200

```bash
# create the vault file with Nexus credentials
ansible-vault create group_vars/vault.yml
#   nexus_user: ...
#   nexus_password: ...

# first-time setup of Java, Tomcat and Apache
ansible-playbook -i hosts.ini setup.yml

# deploy a version, one server at a time
ansible-playbook -i hosts.ini deploy.yml -e app_version=1.4.2 --ask-vault-pass
```

If you forget `-e app_version`, the play fails at the first task with a clear message.

## Problems I faced / Notes

- `serial: 1` matters. If the new version is bad, only the first server goes down and rolls back. The second server keeps serving the old version.
- The health check waits up to 2 minutes (12 retries x 10 seconds). Tomcat needs time to unpack and start a big WAR, so a single check was failing good releases.
- Rollback uses a `block` / `rescue`. On the very first deploy there is no `previous.war`, so nothing is rolled back and the host just fails.
- On RHEL with SELinux, Apache could not connect to Tomcat until `httpd_can_network_connect` was turned on. The role does this now.
- Tomcat is installed into a versioned folder with `/opt/tomcat` as a symlink, so changing `tomcat_version` is a simple switch.

## Next steps

- Handle the Apache log path on Ubuntu (the vhost uses `logs/...`, which fits the RHEL layout).
- Take each host out of the load balancer pool while it is being deployed.
- Add a `requirements.yml` for the collections.
