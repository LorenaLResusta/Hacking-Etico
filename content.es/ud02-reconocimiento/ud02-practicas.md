---
title: "UD02 · Prácticas"
weight: 2
bookToc: true
---

# UD02 · Prácticas

{{< ra "RA3:a,b" "RA1:h" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [2.1 OSINT sin tocar el objetivo](#práctica-21--osint-sin-tocar-el-objetivo) | Guiada | ●○○ | 2 | RA3: a |
| [2.2 Descubrir y escanear el laboratorio](#práctica-22--descubrir-y-escanear-el-laboratorio) | Guiada | ●●○ | 3 | RA3: b |
| [2.3 Enumeración de servicios y cuentas](#práctica-23--enumeración-de-servicios-y-cuentas) | Autónoma | ●●○ | 2,5 | RA3: b |
| [2.4 Escaneo de vulnerabilidades y verificación](#práctica-24--escaneo-de-vulnerabilidades-y-verificación) | Guiada | ●●○ | 2,5 | RA3: b; RA1: h |
| [2.5 El inventario de MiTienda](#práctica-25--el-inventario-de-mitienda) | Proyecto | ●●○ | 2 | RA3: b |
| **Total** | | | **12 h** | |

---

## Práctica 2.1 · OSINT sin tocar el objetivo

{{< practica num="2.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA3: a" entorno="kali · dig, whois, crt.sh, exiftool" entrega="reconocimiento/pasivo.md" >}}

#### Objetivo

Recoger información de un dominio solo con fuentes públicas y valorar qué expone.

#### Desarrollo

1. El profesorado indica un **dominio autorizado** para la práctica (el del propio centro con permiso de la dirección, uno propio del profesorado o un dominio de prácticas). Anótalo en la cabecera de la entrega junto a la autorización.
2. Registros DNS:

    ```bash
    dig +short A <dominio>; dig +short MX <dominio>; dig +short TXT <dominio>; dig +short NS <dominio>
    ```

    ¿Qué proveedor de correo usa? ¿Qué dice el registro SPF sobre los servicios que envían correo en su nombre?
3. Subdominios por transparencia de certificados: busca `%.<dominio>` en [crt.sh](https://crt.sh/). Anota los que parezcan de pruebas o de administración.
4. Descarga **dos documentos públicos** de la web autorizada y extrae sus metadatos con `exiftool`. ¿Aparecen nombres, versiones de software o rutas internas?
5. Haz lo mismo con **tu propio nombre**: busca qué hay de ti en Internet y en Have I Been Pwned (con tu correo).

#### Defensa

Escribe tres recomendaciones para que la organización exponga menos (limpieza de metadatos, certificados comodín para no revelar nombres, revisar registros TXT).

#### Comprobación

- [ ] No se ha enviado ningún paquete a los servidores del dominio más allá de una navegación normal por su web.
- [ ] Cada dato tiene su fuente.

---

## Práctica 2.2 · Descubrir y escanear el laboratorio

{{< practica num="2.2" tipo="Guiada" duracion="3 h" nivel="2" ra="RA3: b" entorno="kali → web, puente · Nmap · soc (opcional)" entrega="escaneos/*.xml + escaneo.md" >}}

#### Objetivo

Descubrir los equipos de la zona expuesta, sus puertos, servicios y sistemas, y ver la huella que deja cada tipo de escaneo.

#### Desarrollo

1. Descubrimiento: `sudo nmap -sn 192.168.56.0/24 -oA escaneos/descubrimiento`. Excluye tu propia IP y comprueba que solo aparecen máquinas del laboratorio.
2. Escaneo completo TCP de `web` y `puente` con detección de versiones y sistema:

    ```bash
    sudo nmap -sS -sV -O -p- 192.168.56.42,43 -oA escaneos/tcp
    ```

3. UDP de los 100 puertos más comunes: `sudo nmap -sU --top-ports 100 192.168.56.42 -oA escaneos/udp`.
4. Repite el escaneo de `web` con `-sT` y mira `docker logs juice` en `web`: ¿quedan conexiones registradas?
5. Si hay `soc`: busca en Wazuh las alertas de Suricata de los pasos 2 y 4 y anota la hora y la regla.
6. Activa en `web` un cortafuegos que solo permita el puerto 3000 desde `kali` (nftables) y repite el escaneo. ¿Qué cambia en los estados?

#### Comprobación

- [ ] Tienes los ficheros XML de cada escaneo.
- [ ] Explicas la diferencia entre `closed` y `filtered` con tu propio escaneo.
- [ ] Sabes qué técnica dejó más huella y dónde.

---

## Práctica 2.3 · Enumeración de servicios y cuentas

{{< practica num="2.3" tipo="Autónoma" duracion="2,5 h" nivel="2" ra="RA3: b" entorno="kali → puente, meta (vía profesorado) · enum4linux-ng, snmpwalk, smtp-user-enum" entrega="enumeracion.md" >}}

#### Objetivo

Obtener de los servicios expuestos todo lo que entregan sin credenciales: recursos, cuentas y configuración.

#### Enunciado

Para esta práctica el profesorado conecta temporalmente `meta` a la zona expuesta (`192.168.56.41`) y la vuelve a aislar al acabar.

1. Enumera SMB de `meta`: recursos compartidos, usuarios y política de contraseñas.
2. Comprueba si SNMP responde con la comunidad `public` y qué información entrega.
3. Comprueba si el servidor SMTP permite saber si existe un buzón.
4. Construye la lista de **cuentas** encontradas y, para cada servicio, la **configuración** que lo corregiría (desactivar sesiones nulas, comunidad SNMP fuerte o SNMPv3, desactivar `VRFY`).

#### Comprobación

- [ ] Cada cuenta lleva el servicio por el que se obtuvo.
- [ ] Cada fuga de información tiene su corrección concreta.

---

## Práctica 2.4 · Escaneo de vulnerabilidades y verificación

{{< practica num="2.4" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA3: b; RA1: h" entorno="kali · Greenbone Community (contenedores) · searchsploit" entrega="vulnerabilidades.md + informe de Greenbone" >}}

#### Objetivo

Usar un escáner de vulnerabilidades, interpretar su informe y separar hallazgos reales de falsos positivos.

#### Desarrollo

1. Despliega Greenbone Community en `kali` siguiendo la [guía oficial con contenedores](https://greenbone.github.io/docs/latest/22.4/container/index.html). La sincronización de los feeds tarda: hazla **antes** de la sesión.
2. Crea un objetivo con `192.168.56.41` (meta) y lanza una tarea «Full and fast».
3. Exporta el informe. Elige **cinco** resultados de severidad alta o crítica.
4. Para cada uno: busca el CVE en NVD, comprueba la versión real del servicio (paso 2.2) y busca con `searchsploit` si hay explotación pública. Decide: **confirmada**, **probable** o **falso positivo**, y por qué.

#### Comprobación

- [ ] Al menos un resultado se ha descartado o rebajado con un motivo técnico.
- [ ] Cada vulnerabilidad confirmada tiene CVE, CVSS y corrección.

---

## Práctica 2.5 · El inventario de MiTienda

{{< practica num="2.5" tipo="Proyecto" duracion="2 h" nivel="2" ra="RA3: b" entorno="Markdown · resultados de 2.2-2.4" entrega="inventario/inventario.md" >}}

#### Enunciado

Con todo lo anterior, el equipo construye el inventario de la zona expuesta de MiTienda con la tabla del apartado 6 de la teoría y añade:

- Un **diagrama** Mermaid de la red tal como la veis desde `kali`.
- Las **tres vulnerabilidades candidatas** más prometedoras para la UD03, con el porqué.
- Lo que **no** habéis podido ver y por qué (servicios filtrados, la intranet).

#### Comprobación

- [ ] Todo servicio abierto aparece en el inventario.
- [ ] No hay ninguna IP fuera del alcance de la carta de autorización.
