# Fullhan FH8616 (QN-L23PA0904 / QianNiao / YGTek) — Local RTSP, HTTP PTZ & Offline Alerts

Documentación técnica y scripts para liberar y controlar de forma 100 % local (sin nube) cámaras IP basadas en el SoC **Fullhan FH8616** con placa **QN-L23PA0904** (perfil `PYNWN-01`, chip Wi-Fi **ESWIN ECR6600U**, servidor **YGTek RTSP Server 2.0**).

---

## 1. Especificaciones de Hardware y Particiones

* **SoC:** Fullhan FH8616 (ARM + coprocesador ARC con RT-Thread)
* **Placa / Firmware:** `QN-L23PA0904` (`prodid=PYNWN-01`)
* **Wi-Fi USB:** ESWIN ECR6600U (`wlan_ecr6600u_usb.ko`)
* **Sensores soportados:** GalaxyCore (`gc030a`, `gc1084`, `gc2023`, `gc2033`, `gc2053`, `gc2375`)
* **Memoria Flash SPI NOR (8 MB):**
  ```text
  mtdparts=spi0.0:64k(bootstrap),64k(uboot-env),256k(uboot),2496k(kernel),512k(data),512k(res),4288k(app)
  ```
  * `mtd0` (`bootstrap`): SPL / Pre-bootloader
  * `mtd1` (`uboot-env`): Variables de entorno U-Boot
  * `mtd2` (`uboot`): Bootloader principal
  * `mtd3` (`kernel`): Kernel Linux + Initramfs
  * `mtd4` (`data`): Partición persistente JFFS2 (montada en `/app/userdata`)
  * `mtd5` (`res`): Recursos JFFS2
  * `mtd6` (`app`): Sistema de archivos SquashFS (montado en `/app`, solo lectura)

---

## 2. Acceso Root Persistente (Telnet)

El puerto **23/tcp (Telnet)** viene abierto por defecto en muchas unidades. Si tu firmware tiene el acceso restringido o necesitas obtener la contraseña de `root` inicialmente, puedes utilizar los scripts de exploit a través del puerto **1300/tcp** documentados en el repositorio comunitario [pingumacpenguin/FH86XX_Cameras](https://github.com/pingumacpenguin/FH86XX_Cameras).

Una vez dentro por Telnet, como `/etc` vive en memoria RAM y `/app` es SquashFS de solo lectura, el firmware incluye `/app/app_shadow.sh` para cargar contraseñas persistentes desde `/app/userdata/shadow`:

1. Conéctate por Telnet (`telnet <IP_CAMARA>`).
2. Cambia la contraseña de `root` y guárdala en la partición persistente:
   ```sh
   passwd
   cp /etc/shadow /app/userdata/shadow
   chmod 600 /app/userdata/shadow
   sync
   ```
---

## 3. URLs RTSP Locales (Video + Audio)

El binario principal `/app/abin/apollo` (empaquetado con UPX) ejecuta **YGTek RTSP Server 2.0** en el puerto **8554/tcp** y requiere autenticación mediante parámetros en la URI y transporte **TCP**.

* **Flujo Principal (HD - 1280x720, H.264 + Audio PCMA 8kHz):**
  ```text
  rtsp://<IP_CAMARA>:8554/profile0?user=admin_password=tlJwpbo6
  ```
* **Flujo Secundario (SD - 640x360):**
  ```text
  rtsp://<IP_CAMARA>:8554/profile1?user=admin_password=tlJwpbo6
  ```

### Prueba rápida con `ffplay` o `mpv`:
```bash
ffplay -rtsp_transport tcp "rtsp://<IP_CAMARA>:8554/profile0?user=admin_password=tlJwpbo6"
mpv --rtsp-transport=tcp --profile=low-latency "rtsp://<IP_CAMARA>:8554/profile0?user=admin_password=tlJwpbo6"
```
*(Compatible directamente con **Agent DVR**, **Frigate**, **go2rtc** y **Home Assistant** configurando transporte RTSP en modo TCP).*

---

## 4. Control PTZ Local vía HTTP CGI (Sin Nube ni ONVIF)

El demonio `apollo` escucha órdenes internas en el socket abstracto `@jap_server` mediante `/app/bin/cmd`. Los comandos de movimiento PTZ utilizan escala normalizada (`-1.0` a `1.0`):

* **Derecha:** `/app/bin/cmd ptz_move pan_relative 0.1 0`
* **Izquierda:** `/app/bin/cmd ptz_move pan_relative -0.1 0`
* **Arriba:** `/app/bin/cmd ptz_move tilt_relative 0.1 0`
* **Abajo:** `/app/bin/cmd ptz_move tilt_relative -0.1 0`
* **Centro (Home):** `/app/bin/cmd ptz_gohome`
* **Detener (Stop):** `/app/bin/cmd ptz_stop`

### Puente HTTP CGI con BusyBox `httpd` (Persistente en microSD)

Al arrancar, `/app/app_init.sh` busca y ejecuta `/mnt/sd/upgrade/iu.sh` desde la tarjeta microSD. Podemos aprovechar este gancho para levantar el servidor web `httpd` integrado en BusyBox y exponer el control PTZ por HTTP para **Agent DVR** o scripts propios.

1. Crea el script CGI en la tarjeta SD (`/mnt/sd/www/cgi-bin/ptz`):
   ```sh
   mkdir -p /mnt/sd/www/cgi-bin

   cat << 'EOF' > /mnt/sd/www/cgi-bin/ptz
   #!/bin/sh
   echo "Content-type: text/plain"
   echo ""
   case "$QUERY_STRING" in
     *right*) /app/bin/cmd ptz_move pan_relative 0.1 0 ;;
     *left*)  /app/bin/cmd ptz_move pan_relative -0.1 0 ;;
     *up*)    /app/bin/cmd ptz_move tilt_relative 0.1 0 ;;
     *down*)  /app/bin/cmd ptz_move tilt_relative -0.1 0 ;;
     *home*)  /app/bin/cmd ptz_gohome ;;
     *stop*)  /app/bin/cmd ptz_stop ;;
   esac
   echo "OK"
   EOF

   chmod +x /mnt/sd/www/cgi-bin/ptz
   ```

2. Crea el script de autoarranque en `/mnt/sd/upgrade/iu.sh`:
   ```sh
   mkdir -p /mnt/sd/upgrade

   cat << 'EOF' > /mnt/sd/upgrade/iu.sh
   #!/bin/sh
   touch /home/dis_onvif_auth
   httpd -p 8080 -h /mnt/sd/www
   EOF

   chmod +x /mnt/sd/upgrade/iu.sh
   sync
   ```
   *(Nota: Si en algún momento actualizas el firmware oficial mediante SD, elimina antes `/mnt/sd/upgrade/iu.sh`).*

3. **URLs resultantes para Agent DVR (PTZ -> Modelo: HTTP):**
   * **Left:** `http://<IP_CAMARA>:8080/cgi-bin/ptz?left`
   * **Right:** `http://<IP_CAMARA>:8080/cgi-bin/ptz?right`
   * **Up:** `http://<IP_CAMARA>:8080/cgi-bin/ptz?up`
   * **Down:** `http://<IP_CAMARA>:8080/cgi-bin/ptz?down`
   * **Home:** `http://<IP_CAMARA>:8080/cgi-bin/ptz?home`
   * **Stop:** `http://<IP_CAMARA>:8080/cgi-bin/ptz?stop`

---

## 5. Alertas Locales de Movimiento / Detección Humana + Telegram

Cuando la cámara detecta movimiento o una persona (`etype`), envía una petición HTTP GET a la URL configurada en la variable de entorno `qn_push_url`.

### 1. Redirigir las alertas hacia tu servidor local (PC / Raspberry Pi)
En la sesión Telnet de la cámara, apunta `qn_push_url` hacia la IP de tu servidor local:
```sh
fw_setenv qn_push_url "http://<IP_TU_SERVIDOR>:8095/icp/mesger.html"
apenv set qn_push_url "http://<IP_TU_SERVIDOR>:8095/icp/mesger.html"
```

### 2. Script receptor en Python con envío de captura HD a Telegram (`camara_telegram.py`)
```python
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.parse import urlparse, parse_qs
import subprocess
import time

CAM_IP = "192.168.1.209"
RTSP_URL = f"rtsp://{CAM_IP}:8554/profile0?user=admin_password=tlJwpbo6"
PUERTO_ALERTAS = 8095

BOT_TOKEN = "TU_TOKEN_DE_BOTFATHER"
CHAT_ID = "TU_CHAT_ID"
COOLDOWN_SEGUNDOS = 15

ultima_alerta = 0

def capturar_y_enviar_telegram(mensaje):
    foto_tmp = "/tmp/alerta_camara.jpg"
    subprocess.run([
        "ffmpeg", "-y", "-rtsp_transport", "tcp",
        "-i", RTSP_URL, "-frames:v", "1", "-q:v", "2", foto_tmp
    ], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, timeout=8)

    subprocess.run([
        "curl", "-s", "-X", "POST", f"https://telegram.org{BOT_TOKEN}/sendPhoto",
        "-F", f"chat_id={CHAT_ID}",
        "-F", f"caption={mensaje}",
        "-F", f"photo=@{foto_tmp}"
    ], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, timeout=10)

class ReceptorAlertas(BaseHTTPRequestHandler):
    def do_GET(self):
        global ultima_alerta
        params = parse_qs(urlparse(self.path).query)
        etype = params.get("etype", ["?"])

        ahora = time.time()
        if ahora - ultima_alerta >= COOLDOWN_SEGUNDOS:
            ultima_alerta = ahora
            hora_str = time.strftime("%H:%M:%S")
            texto = f"🚨 Alerta Cámara IP ({hora_str}) - Evento: {etype}"
            print(texto)
            try:
                capturar_y_enviar_telegram(texto)
            except Exception as e:
                print(f"Error Telegram: {e}")

        self.send_response(200)
        self.send_header("Content-type", "application/json")
        self.end_headers()
        self.wfile.write(b'{"status":0,"msg":"ok"}')

    def log_message(self, format, *args):
        pass

if __name__ == "__main__":
    server = HTTPServer(("0.0.0.0", PUERTO_ALERTAS), ReceptorAlertas)
    print(f"Escuchando alertas en puerto {PUERTO_ALERTAS}...")
    server.serve_forever()
```

---

## 6. Utilidades Extra Descubiertas en `/app/bin/cmd`

* **Capturar foto JPEG directa del sensor:**
  `/app/bin/cmd cap_jpg 80 0 /tmp/foto.jpg 1920 1080`
* **Cambiar bitrate de video al vuelo (kbps):**
  `/app/bin/cmd change_bitrate 0 2048`
* **Guardar / ir a presets PTZ:**
  `/app/bin/cmd ptz_set_preset 1` / `/app/bin/cmd ptz_goto_preset 1`
* **Control de luz blanca / IR:**
  `/app/bin/cmd light_ctrl 1` (encender) / `/app/bin/cmd light_ctrl 0` (apagar)
