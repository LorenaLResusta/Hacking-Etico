---
title: "Entorno de laboratorio"
weight: 4
bookToc: true
---

# Entorno de laboratorio

En este módulo **solo se ataca lo que es tuyo**. El laboratorio reproduce una pequeña organización con máquinas que se instalan vulnerables a propósito, en una red que no toca la del centro ni Internet. Todo se puede romper sin consecuencias y se restaura con una instantánea.

## 1. Máquinas y redes

Se usan dos redes de VirtualBox (o Proxmox): una **red solo-anfitrión** `192.168.56.0/24`, que es la «zona expuesta» de MiTienda, y una **red interna** `10.10.20.0/24`, la «intranet», a la que solo se llega a través de `puente`. Ninguna máquina usa adaptador **puente** con la red física.

```mermaid
flowchart LR
    subgraph EXP[Zona expuesta 192.168.56.0/24]
      KALI[kali · .40<br/>Kali Linux<br/>equipo auditor]
      WEB[web · .43<br/>Debian 13 + Docker<br/>Juice Shop, DVWA, WebGoat]
      PUENTE[puente · .42<br/>Debian 13<br/>dos tarjetas]
    end
    subgraph INT[Intranet 10.10.20.0/24]
      META[meta · .11<br/>Metasploitable 2]
      SOC[soc · .30<br/>Wazuh opcional]
    end
    KALI --> WEB
    KALI --> PUENTE
    PUENTE --- META
    PUENTE --- SOC
    AP[(Punto de acceso<br/>Wi-Fi del aula<br/>sin salida a la red del centro)] -. UD06 .- KALI
```

| Máquina | Sistema | CPU / RAM / disco | Función |
|---|---|---|---|
| `kali` | Kali Linux (versión actual) | 2 CPU · 4 GB · 40 GB | Equipo del auditor. Todas las pruebas salen de aquí |
| `web` | Debian 13 + Docker Engine | 2 CPU · 4 GB · 30 GB | Aplicaciones web vulnerables a propósito: [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), [DVWA](https://github.com/digininja/DVWA), [WebGoat](https://owasp.org/www-project-webgoat/) |
| `puente` | Debian 13 | 1 CPU · 1 GB · 10 GB | Servidor con una cuenta de contraseña débil y dos tarjetas: el salto a la intranet (UD04) |
| `meta` | [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/) | 1 CPU · 512 MB · 8 GB | Linux lleno de servicios antiguos. **Nunca** con salida a Internet |
| `soc` | Debian 13 + Wazuh (opcional) | 4 CPU · 8 GB · 60 GB | El de [Incidentes de ciberseguridad](https://lorenalresusta.github.io/Incidentes-Seguridad/guia/entorno/), para ver cada prueba desde el lado azul |

> [!TIP]
> Con 16 GB de RAM caben `kali`, `web`, `puente` y `meta` a la vez. `soc` solo se enciende en las prácticas de equipo azul, o se comparte uno por aula.

## 2. Preparar `web`

```bash
sudo apt update && sudo apt install -y git curl jq
# Docker Engine desde el repositorio oficial: https://docs.docker.com/engine/install/debian/
# Las aplicaciones escuchan SOLO en la IP del laboratorio, nunca en 0.0.0.0
docker run -d --name juice --restart unless-stopped -p 192.168.56.43:3000:3000 bkimminich/juice-shop
docker run -d --name dvwa  --restart unless-stopped -p 192.168.56.43:8080:80   vulnerables/web-dvwa
docker run -d --name goat  --restart unless-stopped -p 192.168.56.43:8081:8080 webgoat/webgoat
```

> [!WARNING]
> Estas imágenes son **vulnerables a propósito**. Si publicas un puerto en `0.0.0.0` y la máquina tiene una tarjeta en la red del centro, cualquiera de esa red puede entrar. Comprueba con `ss -tlnp` que solo escuchan en `192.168.56.43`.

## 3. Herramientas por unidad

Todas vienen en Kali salvo que se indique.

| Unidad | Herramientas |
|---|---|
| UD01 | MITRE ATT&CK Navigator, calculadora CVSS 4.0 de FIRST, NVD, Tor Browser (solo para conocerlo), Wazuh y Suricata (comparativa) |
| UD02 | whois, dig, crt.sh, theHarvester (sobre el dominio ficticio), Nmap, Netdiscover, enum4linux-ng, Greenbone/OpenVAS (contenedor) |
| UD03 | Wireshark, tcpdump, Ettercap o Bettercap, Metasploit Framework, searchsploit, linPEAS |
| UD04 | OpenSSH, Evil-WinRM (si hay Windows), John the Ripper, hashcat, túneles SSH, chkrootkit, rkhunter, Wazuh FIM |
| UD05 | Navegador con FoxyProxy, OWASP ZAP, Burp Suite Community, Nikto, sqlmap, ffuf, Python 3 con Selenium |
| UD06 | Adaptador USB con modo monitor (chipset compatible), suite aircrack-ng, Kismet, Wireshark, bluetoothctl, lector NFC (opcional) |

## 4. Normas del laboratorio

> [!CAUTION]
> El artículo 197 bis del Código Penal castiga a quien acceda a un sistema **vulnerando las medidas de seguridad y sin estar autorizado**, y el 197 ter a quien produzca o facilite herramientas para ello con esa intención. Que el objetivo sea «del centro», «de un amigo que no le importa» o «solo para mirar» **no es una autorización**.

1. Las pruebas salen **solo** de `kali` y van **solo** contra `web`, `puente`, `meta` y el punto de acceso del aula. Nada más.
2. Antes de cada práctica: **instantánea** de las máquinas objetivo. Al terminar: se restauran.
3. Las máquinas vulnerables no tienen salida a Internet. Si una práctica necesita descargar algo, se hace antes y se desconecta.
4. En OSINT solo se investiga el dominio ficticio de MiTienda, tu propio rastro o lo que indique el profesorado con permiso. Nunca a compañeros ni a personas reales.
5. El punto de acceso Wi-Fi del aula es **de la clase**, no se conecta a la red del centro y su contraseña la pone el profesorado. No se captura ni se ataca ninguna otra red, aunque se vea en la lista.
6. Las contraseñas que se auditan son **las que tú generas** para la práctica. Nunca hashes reales ni filtraciones.
7. Si algo se sale del laboratorio (una IP que no reconoces, un escaneo que llega a la red del centro), **paras y avisas** al profesorado. Avisar nunca resta nota.

## 5. Compromiso del laboratorio

Antes de la primera práctica cada estudiante firma este compromiso. Se guarda con el resto de documentación del curso.

{{< descarga "recursos/guia/compromiso-laboratorio.md" >}}

## 6. Comprobación

Desde `kali`:

```bash
ip -br a                                   # solo 192.168.56.40 (y NAT si el profesorado lo permite)
ping -c1 192.168.56.43 && ping -c1 192.168.56.42
curl -s -o /dev/null -w "%{http_code}\n" http://192.168.56.43:3000/   # 200: Juice Shop responde
ping -c1 -W1 10.10.20.11 || echo "Bien: la intranet no se ve directamente"
```
