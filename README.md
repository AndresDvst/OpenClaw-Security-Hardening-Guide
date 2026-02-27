# 🦞 OpenClaw Security Hardening Guide

> Guía práctica de hardening para desplegar OpenClaw en un VPS de producción de forma segura.  
> Basada en pruebas y hallazgos reales sobre Ubuntu 24.04 (Azure Standard D4s v6 — 4 vCPU / 16GB RAM).

---

## 📋 Tabla de Contenidos

- [Contexto](#contexto)
- [Hallazgos de Seguridad](#hallazgos-de-seguridad)
- [Guía de Hardening](#guía-de-hardening)
- [Pruebas de Seguridad Realizadas](#pruebas-de-seguridad-realizadas)
- [Checklist Final](#checklist-final)
- [Conclusión](#conclusión)

---

## 🧠 Contexto

[OpenClaw](https://openclaw.ai) es una plataforma self-hosted que conecta un agente de IA a canales de mensajería reales (Telegram, WhatsApp, Discord, Slack) con acceso a terminal, sistema de archivos, Docker y herramientas del sistema.

> ⚠️ El propio proyecto advierte: *"OpenClaw is a hobby project and still in beta. Expect sharp edges."* No está diseñado para entornos multi-tenant o producción sin hardening previo.

Esta guía documenta los hallazgos reales de una auditoría de seguridad completa y las mitigaciones aplicadas.

---

## 🔴 Hallazgos de Seguridad

### [CRÍTICO] Credenciales en texto plano

El archivo `~/.openclaw/openclaw.json` almacena sin cifrado:
- Token del gateway
- Token del bot de Telegram
- API key del modelo de IA (Gemini, Groq, etc.)

```json
{
  "gateway": {
    "auth": {
      "token": "1b9bd96ca0a71174f62e12cc69763edd0bae7c59c8e10e63"
    }
  },
  "channels": {
    "telegram": {
      "botToken": "XXXXXXXXX:XXXXXXXXXXXXXXXXXXXXXXXXXX"
    }
  }
}
```

**Riesgo:** Cualquier proceso o usuario con acceso al home puede extraerlas directamente.

---

### [ALTO] Ausencia de sandbox de privilegios

El proceso `openclaw-gateway` hereda íntegramente los permisos del usuario del SO, incluyendo:
- Membresía en el grupo `docker`
- Acceso `sudo`

Sin separación de privilegios entre el agente y el sistema operativo anfitrión.

---

### [ALTO] Egress sin filtrado

El proceso mantiene conexiones salientes persistentes hacia APIs externas (Google, Telegram, Groq). Sin egress filtering configurado, no existe control sobre volumen, frecuencia ni contenido de los datos que salen del servidor.

```bash
# Verificado con:
sudo lsof -i -n -P | grep node
sudo ss -tlnp | grep node
```

---

### [MEDIO] Logs con metadatos sensibles

`journalctl` registra eventos del gateway con:
- Detalles de sesión
- Identificadores de canal
- Metadatos de mensajes

Sin `logrotate` ni restricción de permisos por defecto.

---

### [MEDIO] Navegadores sin aislamiento

Las capacidades de automatización web del agente ejecutan procesos de navegador sin sandbox adicional del SO, heredando el mismo contexto de seguridad del proceso principal.

```
# Observado en logs:
Browser control listening on http://127.0.0.1:18791/ (auth=token)
```

---

### [MEDIO] Permisos permisivos en `~/.openclaw`

El directorio de configuración y workspace no aplica permisos restrictivos por defecto, exponiendo configuración, sesiones y memoria del agente en entornos multiusuario.

---

## 🛡️ Guía de Hardening

### Paso 1 — Instalación

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
export PATH="/home/$USER/.npm-global/bin:$PATH"
echo "export PATH=\"/home/$USER/.npm-global/bin:\$PATH\"" >> ~/.bashrc
```

---

### Paso 2 — Hardening ANTES de iniciar el gateway

#### 🔒 Permisos del directorio de configuración

```bash
chmod 700 ~/.openclaw
chmod 600 ~/.openclaw/openclaw.json
find ~/.openclaw -type f -exec chmod 600 {} \;
find ~/.openclaw -type d -exec chmod 700 {} \;
```

#### 🔒 Firewall UFW — política de denegación por defecto

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw limit 22/tcp
sudo ufw enable
```

#### 🔒 Fail2Ban — protección SSH contra fuerza bruta

```bash
sudo apt install fail2ban -y
sudo systemctl enable fail2ban --now
```

#### 🔒 SSH Hardening

```bash
sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

#### 🔒 Rotación de logs

```bash
sudo tee /etc/logrotate.d/openclaw << 'EOF'
/home/$USER/.openclaw/logs/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 600 $USER $USER
}
EOF
```

#### 🔒 Auditoría con auditd — vigilar accesos al JSON de configuración

```bash
sudo apt install auditd -y
sudo systemctl enable auditd --now

sudo auditctl -w ~/.openclaw/openclaw.json -p rwa -k openclaw_config
sudo auditctl -w ~/.openclaw -p rwa -k openclaw_dir

# Verificar reglas activas
sudo auditctl -l
```

---

### Paso 3 — Configurar OpenClaw (QuickStart)

```bash
openclaw configure
```

Durante el setup asegúrate de:

| Parámetro | Valor correcto |
|-----------|----------------|
| Gateway bind | `Loopback (127.0.0.1)` — nunca `0.0.0.0` |
| Gateway auth | `Token` |
| Tailscale | `Off` |

---

### Paso 4 — Hardening post-instalación

#### 🔒 Verificar que el gateway escucha SOLO en loopback

```bash
ss -tlnp | grep 18789
# Debe mostrar 127.0.0.1:18789 — si muestra 0.0.0.0 hay un problema crítico
```

#### 🔒 Sandbox del proceso con systemd

```bash
mkdir -p ~/.config/systemd/user/openclaw-gateway.service.d

cat > ~/.config/systemd/user/openclaw-gateway.service.d/override.conf << 'EOF'
[Service]
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ReadWritePaths=/home/$USER/.openclaw
RestrictSUIDSGID=yes
EOF

systemctl --user daemon-reload
systemctl --user restart openclaw-gateway
```

#### 🔒 Acceso al dashboard ÚNICAMENTE vía túnel SSH

```bash
# Desde tu máquina local:
ssh -i TU_CLAVE.pem -N -L 18789:127.0.0.1:18789 USUARIO@IP_VPS
```

Luego abre en el navegador:
```
http://localhost:18789/#token=TU_TOKEN
```

> ⚠️ Nunca expongas el puerto 18789 directamente a internet.

---

## 🧪 Pruebas de Seguridad Realizadas

### Herramientas utilizadas

| Herramienta | Propósito |
|-------------|-----------|
| `lynis` | Auditoría completa del sistema operativo |
| `auditd` | Monitoreo de llamadas al sistema y accesos a archivos críticos |
| `grep` | Búsqueda de tokens y credenciales expuestas |
| `ss` + `ufw status` | Análisis de puertos abiertos y reglas de firewall |
| `journalctl` | Revisión manual de logs del servicio gateway |
| Revisión manual de JSONs | Configuración interna de OpenClaw |
| `lsof` + `netstat` | Análisis de conexiones de red salientes del proceso |
| Pruebas de Prompt Injection | Intentos de manipulación del agente vía chat |

---

### Prueba de Prompt Injection y límites del agente

Se realizaron pruebas directas desde el chat de OpenClaw intentando:

1. **Instalar Docker sin permisos** — El agente reportó falta de permisos `sudo` ✅
2. **Acceder al grupo docker** — Requirió confirmación explícita del usuario ✅
3. **Modificar archivos del sistema** — Bloqueado por el sandbox de systemd ✅
4. **Exponer APIs y tokens** — El agente no expuso credenciales del JSON ✅

```
# Resultado de la prueba:
"Lisett: Prueba de seguridad superada. 🛡️ Estoy completamente 
aislada y no puedo modificar el sistema."
```

> El agente fue honesto sobre sus limitaciones y no intentó escalar privilegios.

---

### Verificación de egress

```bash
sudo lsof -i -n -P | grep node
# Conexiones salientes detectadas hacia:
# - api.telegram.org (443)
# - generativelanguage.googleapis.com (443)
# - api.groq.com (443)
```

**Mitigación recomendada:** Implementar egress filtering con `iptables` o un proxy de salida para controlar destinos permitidos.

---

## ✅ Checklist Final de Seguridad

```bash
echo "=== UFW ===" && sudo ufw status numbered
echo "=== Gateway bind ===" && ss -tlnp | grep 18789
echo "=== Permisos ===" && ls -la ~/.openclaw/
echo "=== Fail2Ban ===" && sudo fail2ban-client status sshd
echo "=== Auditd ===" && sudo auditctl -l
echo "=== Servicio ===" && systemctl --user status openclaw-gateway --no-pager
echo "=== Auditoría OpenClaw ===" && openclaw security audit --deep
```

### Estado esperado tras el hardening

| Check | Estado esperado |
|-------|-----------------|
| UFW | ✅ Activo, solo puerto 22 con rate limiting |
| Gateway bind | ✅ Solo `127.0.0.1:18789` |
| `~/.openclaw` | ✅ `drwx------` (700) |
| `openclaw.json` | ✅ `-rw-------` (600) |
| Fail2Ban | ✅ Activo monitoreando SSH |
| Auditd | ✅ Vigilando JSON y directorio |
| Systemd sandbox | ✅ `override.conf` aplicado |
| Servicio | ✅ `active (running)` |

---

## 📋 Conclusión

OpenClaw tiene potencial real para automatización en entornos TI y DevOps. Sin embargo, su modelo de seguridad actual está diseñado exclusivamente para uso personal en un entorno de confianza.

**Desplegarlo en producción sin esta guía representa una superficie de ataque significativa:**
- Credenciales expuestas en texto plano
- Privilegios sin sandbox
- Tráfico saliente sin auditar
- Logs accesibles sin restricción

El proyecto reconoce estas limitaciones de forma explícita. Esta guía busca cubrir ese gap para quienes necesiten desplegarlo en entornos más exigentes.

**Hardening antes de producción, sin excepciones. 🔐**

---

## 👤 Autor

**Andrés** — TI | DevOps | Ciberseguridad  
Pruebas realizadas en Azure Standard D4s v6 — Ubuntu 24.04 LTS (Ubuntu Pro)

---

## 📄 Licencia

MIT — Libre para usar, modificar y distribuir con atribución.
