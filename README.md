# ubuntu-docker-pterodactyl

Specs
```bash
       Icon name: computer-vm
         Chassis: vm
  Virtualization: kvm
Operating System: Ubuntu 24.04.4 LTS
          Kernel: Linux 6.8.0-124-generic
    Architecture: x86-64
 Hardware Vendor: QEMU
  Hardware Model: Standard PC _i440FX + PIIX, 1996_
Firmware Version: rel-1.16.3-0-ga6ed6b701f0a-prebuilt.qemu.org
   Firmware Date: Tue 2014-04-01
    Firmware Age: 12y 2month 3w 3d
```

setup:
```
python3 - <<'PY'
from pathlib import Path
admin_password = "ChangeMe-" + __import__("secrets").token_hex(6)
db_password = __import__("secrets").token_hex(16)

script = f'''#!/usr/bin/env bash
set -Eeuo pipefail

PANEL_HOST="207.180.240.241"
TIMEZONE="Europe/Berlin"
ADMIN_EMAIL="admin@local.invalid"
ADMIN_USERNAME="admin"
ADMIN_FIRSTNAME="Admin"
ADMIN_LASTNAME="Admin"
ADMIN_PASSWORD="{admin_password}"
DB_PASSWORD="{db_password}"
LETS_ENCRYPT_ENABLE="false"
LETS_ENCRYPT_EMAIL="admin@local.invalid"

APP_DIR="/var/www/pterodactyl"
PHP_VERSION="8.3"
PTERO_DB_NAME="panel"
PTERO_DB_USER="pterodactyl"
SUMMARY_FILE="/root/pterodactyl-install-summary.txt"
FINAL_SCHEME="http"
APP_URL="http://$PANEL_HOST"

red() {{ printf '\\033[1;31m%s\\033[0m\\n' "$*"; }}
green() {{ printf '\\033[1;32m%s\\033[0m\\n' "$*"; }}
yellow() {{ printf '\\033[1;33m%s\\033[0m\\n' "$*"; }}
blue() {{ printf '\\033[1;34m%s\\033[0m\\n' "$*"; }}

trap 'red "Fehler in Zeile $LINENO. Schau in die Ausgabe oben."' ERR

require_root() {{
  if [[ $EUID -ne 0 ]]; then
    red "Bitte als root ausführen."
    exit 1
  fi
}}

require_supported_ubuntu() {{
  . /etc/os-release
  if [[ "${{ID:-}}" != "ubuntu" ]]; then
    red "Nur Ubuntu wird unterstützt. Gefunden: ${{ID:-unbekannt}}"
    exit 1
  fi
  case "${{VERSION_ID:-}}" in
    22.04|24.04) ;;
    *)
      red "Dieses Skript unterstützt Ubuntu 22.04 und 24.04. Gefunden: ${{VERSION_ID:-unbekannt}}"
      exit 1
      ;;
  esac
}}

check_virtualization() {{
  local virt
  virt="$(systemd-detect-virt 2>/dev/null || true)"
  if [[ "$virt" == "openvz" || "$virt" == "lxc" ]]; then
    yellow "Warnung: $virt erkannt. Docker/Wings kann dort problematisch sein."
  fi
}}

escape_sed_replacement() {{
  printf '%s' "$1" | sed -e 's/[&|]/\\\\&/g'
}}

set_env_value() {{
  local key="$1"
  local value="$2"
  local file="$3"
  local escaped
  escaped="$(escape_sed_replacement "$value")"
  if grep -qE "^${{key}}=" "$file"; then
    sed -i "s|^${{key}}=.*|${{key}}=${{escaped}}|" "$file"
  else
    echo "${{key}}=${{value}}" >> "$file"
  fi
}}

install_base_dependencies() {{
  blue "[1/10] Basis-Pakete installieren"
  export DEBIAN_FRONTEND=noninteractive
  apt update
  apt -y upgrade
  apt -y install software-properties-common curl apt-transport-https ca-certificates gnupg lsb-release unzip git tar jq certbot python3-certbot-nginx
}}

setup_pterodactyl_repos() {{
  blue "[2/10] Repositories einrichten"
  . /etc/os-release
  if [[ "${{VERSION_ID:-}}" == "22.04" ]]; then
    LC_ALL=C.UTF-8 add-apt-repository -y ppa:ondrej/php
  fi
  curl -fsSL https://packages.redis.io/gpg | gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
  echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/redis.list >/dev/null
  apt update
}}

install_panel_stack() {{
  blue "[3/10] Pterodactyl-Abhängigkeiten installieren"
  apt -y install nginx mariadb-server redis-server php${{PHP_VERSION}} php${{PHP_VERSION}}-common php${{PHP_VERSION}}-cli php${{PHP_VERSION}}-gd php${{PHP_VERSION}}-mysql php${{PHP_VERSION}}-mbstring php${{PHP_VERSION}}-bcmath php${{PHP_VERSION}}-xml php${{PHP_VERSION}}-fpm php${{PHP_VERSION}}-curl php${{PHP_VERSION}}-zip composer
  systemctl enable --now nginx mariadb redis-server php${{PHP_VERSION}}-fpm
}}

install_docker_official() {{
  blue "[4/10] Docker aus dem offiziellen APT-Repository installieren"
  apt remove -y docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc || true
  install -m 0755 -d /etc/apt/keyrings
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
  chmod a+r /etc/apt/keyrings/docker.asc
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${{VERSION_CODENAME}}") stable" | tee /etc/apt/sources.list.d/docker.list >/dev/null
  apt update
  apt -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  systemctl enable --now docker
}}

configure_database() {{
  blue "[5/10] Datenbank anlegen"
  mariadb <<SQL
CREATE DATABASE IF NOT EXISTS \`${{PTERO_DB_NAME}}\`;
CREATE USER IF NOT EXISTS '${{PTERO_DB_USER}}'@'127.0.0.1' IDENTIFIED BY '${{DB_PASSWORD}}';
ALTER USER '${{PTERO_DB_USER}}'@'127.0.0.1' IDENTIFIED BY '${{DB_PASSWORD}}';
GRANT ALL PRIVILEGES ON \`${{PTERO_DB_NAME}}\`.* TO '${{PTERO_DB_USER}}'@'127.0.0.1';
FLUSH PRIVILEGES;
SQL
}}

download_panel() {{
  blue "[6/10] Pterodactyl Panel herunterladen"
  mkdir -p "$APP_DIR"
  cd "$APP_DIR"
  curl -L https://github.com/pterodactyl/panel/releases/latest/download/panel.tar.gz -o panel.tar.gz
  tar -xzf panel.tar.gz
  rm -f panel.tar.gz
  chmod -R 755 storage/* bootstrap/cache/ || true
  cp -n .env.example .env
  COMPOSER_ALLOW_SUPERUSER=1 composer install --no-dev --optimize-autoloader --no-interaction
}}

configure_panel_env() {{
  blue "[7/10] Panel konfigurieren"
  cd "$APP_DIR"
  php artisan key:generate --force
  set_env_value "APP_ENV" "production" .env
  set_env_value "APP_DEBUG" "false" .env
  set_env_value "APP_URL" "$APP_URL" .env
  set_env_value "APP_TIMEZONE" "$TIMEZONE" .env
  set_env_value "APP_SERVICE_AUTHOR" "$LETS_ENCRYPT_EMAIL" .env
  set_env_value "TRUSTED_PROXIES" "*" .env
  set_env_value "DB_CONNECTION" "mysql" .env
  set_env_value "DB_HOST" "127.0.0.1" .env
  set_env_value "DB_PORT" "3306" .env
  set_env_value "DB_DATABASE" "$PTERO_DB_NAME" .env
  set_env_value "DB_USERNAME" "$PTERO_DB_USER" .env
  set_env_value "DB_PASSWORD" "$DB_PASSWORD" .env
  set_env_value "CACHE_DRIVER" "redis" .env
  set_env_value "SESSION_DRIVER" "redis" .env
  set_env_value "QUEUE_CONNECTION" "redis" .env
  set_env_value "REDIS_HOST" "127.0.0.1" .env
  set_env_value "REDIS_PASSWORD" "null" .env
  set_env_value "REDIS_PORT" "6379" .env
  php artisan migrate --seed --force
  php artisan p:user:make --email="$ADMIN_EMAIL" --username="$ADMIN_USERNAME" --name-first="$ADMIN_FIRSTNAME" --name-last="$ADMIN_LASTNAME" --password="$ADMIN_PASSWORD" --admin=1
  chown -R www-data:www-data "$APP_DIR"
  find "$APP_DIR/storage" -type d -exec chmod 775 {{}} \\;
  find "$APP_DIR/bootstrap/cache" -type d -exec chmod 775 {{}} \\;
  php artisan config:clear || true
  php artisan cache:clear || true
  php artisan view:clear || true
}}

configure_cron_and_queue() {{
  blue "[8/10] Cron und Queue Worker einrichten"
  cat >/etc/cron.d/pterodactyl <<'CRON'
* * * * * www-data php /var/www/pterodactyl/artisan schedule:run >> /dev/null 2>&1
CRON
  chmod 0644 /etc/cron.d/pterodactyl

  cat >/etc/systemd/system/pteroq.service <<'SERVICE'
[Unit]
Description=Pterodactyl Queue Worker
After=redis-server.service

[Service]
User=www-data
Group=www-data
Restart=always
ExecStart=/usr/bin/php /var/www/pterodactyl/artisan queue:work --queue=high,standard,low --sleep=3 --tries=3
StartLimitInterval=180
StartLimitBurst=30
RestartSec=5s

[Install]
WantedBy=multi-user.target
SERVICE

  systemctl daemon-reload
  systemctl enable --now pteroq.service
}}

configure_nginx() {{
  blue "[9/10] NGINX konfigurieren"
  cat >/etc/nginx/sites-available/pterodactyl.conf <<NGINX
server {{
    listen 80;
    server_name ${{PANEL_HOST}};
    root ${{APP_DIR}}/public;
    index index.php;
    access_log /var/log/nginx/pterodactyl.app-access.log;
    error_log /var/log/nginx/pterodactyl.app-error.log warn;
    client_max_body_size 100m;
    client_body_timeout 120s;
    sendfile off;

    location / {{
        try_files \\$uri \\$uri/ /index.php?\\$query_string;
    }}

    location = /favicon.ico {{ access_log off; log_not_found off; }}
    location = /robots.txt {{ access_log off; log_not_found off; }}

    location ~ \\.php$ {{
        fastcgi_split_path_info ^(.+\\.php)(/.+)$;
        fastcgi_pass unix:/run/php/php${{PHP_VERSION}}-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param PHP_VALUE "upload_max_filesize = 100M \\n post_max_size=100M";
        fastcgi_param SCRIPT_FILENAME \\$document_root\\$fastcgi_script_name;
        fastcgi_param HTTP_PROXY "";
        fastcgi_intercept_errors off;
        fastcgi_buffer_size 16k;
        fastcgi_buffers 4 16k;
        fastcgi_connect_timeout 300;
        fastcgi_send_timeout 300;
        fastcgi_read_timeout 300;
    }}

    location ~ /\\.ht {{
        deny all;
    }}
}}
NGINX

  rm -f /etc/nginx/sites-enabled/default
  ln -sf /etc/nginx/sites-available/pterodactyl.conf /etc/nginx/sites-enabled/pterodactyl.conf
  nginx -t
  systemctl reload nginx
}}

write_summary() {{
  local final_url="${{FINAL_SCHEME}}://${{PANEL_HOST}}"
  cat >"$SUMMARY_FILE" <<SUMMARY
Pterodactyl Installation abgeschlossen
====================================
Panel URL: ${{final_url}}
Admin E-Mail: ${{ADMIN_EMAIL}}
Admin Username: ${{ADMIN_USERNAME}}
Admin Passwort: ${{ADMIN_PASSWORD}}
Datenbankname: ${{PTERO_DB_NAME}}
Datenbankuser: ${{PTERO_DB_USER}}
Datenbankpasswort: ${{DB_PASSWORD}}
Docker Version: $(docker --version 2>/dev/null || echo 'nicht erkannt')
Compose Version: $(docker compose version 2>/dev/null || echo 'nicht erkannt')
Zeitpunkt: $(date -Is)
SUMMARY
  chmod 600 "$SUMMARY_FILE"

  echo
  green "Fertig."
  green "Panel-Link: ${{final_url}}"
  green "Admin Login: ${{ADMIN_EMAIL}} / ${{ADMIN_PASSWORD}}"
  blue "Zusammenfassung: ${{SUMMARY_FILE}}"
}}

main() {{
  require_root
  require_supported_ubuntu
  check_virtualization
  install_base_dependencies
  setup_pterodactyl_repos
  install_panel_stack
  install_docker_official
  configure_database
  download_panel
  configure_panel_env
  configure_cron_and_queue
  configure_nginx
  write_summary
}}

main "$@"
'''
Path("/root/setup.sh").write_text(script, encoding="utf-8")
PY
chmod +x /root/setup.sh && bash /root/setup.sh
``
```
