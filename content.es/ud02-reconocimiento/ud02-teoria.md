---
title: "UD02 · Teoría"
weight: 1
bookToc: true
---

# UD02 · Reconocimiento y escaneo

## Resumen del tema

El **reconocimiento** (*footprinting*) reúne información sobre el objetivo. Es **pasivo** si no se envía nada a sus sistemas (fuentes públicas) y **activo** si se interactúa con ellos (*fingerprinting*: escaneo de puertos, identificación de servicios, enumeración). Cuanto mejor es el reconocimiento, menos ruido hace el resto de la auditoría.

{{< ra "RA3:a,b" "RA1:h" >}}

### Objetivos de aprendizaje

- Recoger información de un objetivo con técnicas pasivas y valorar qué expone la organización sin saberlo.
- Descubrir equipos y servicios con técnicas activas y entender qué hace cada tipo de escaneo.
- Enumerar servicios, recursos compartidos y cuentas de usuario.
- Relacionar versiones con vulnerabilidades conocidas y construir un inventario.
- Saber qué huella deja cada técnica en los sistemas de detección.

---

## 1. Reconocimiento pasivo

| Fuente | Qué revela | Herramientas |
|---|---|---|
| **DNS** | Subdominios, servidores de correo (MX), proveedores (SPF en TXT) | `dig`, `host`, `dnsrecon` |
| **WHOIS y RIR** | Titular del dominio, rangos de IP asignados | `whois`, RIPE Database |
| **Transparencia de certificados** | Todos los nombres para los que se ha emitido un certificado TLS | [crt.sh](https://crt.sh/) |
| **Buscadores** | Documentos, paneles de administración indexados, errores | Operadores `site:`, `filetype:`, `intitle:` (*Google dorks*) |
| **Buscadores de dispositivos** | Servicios expuestos a Internet y sus versiones | Shodan, Censys (consulta) |
| **Archivo web** | Versiones antiguas de la web, rutas olvidadas | Wayback Machine |
| **Metadatos** | Autores, software y rutas internas en PDF y ofimática | `exiftool` |
| **Redes sociales y ofertas de empleo** | Nombres, cargos, formato del correo, tecnologías usadas | Búsqueda manual, theHarvester |
| **Filtraciones** | Si los correos de la organización aparecen en brechas | Have I Been Pwned (solo dominios propios verificados) |

> [!WARNING]
> Que una información sea pública no significa que se pueda tratar sin límites: los nombres, correos y cargos de personas son **datos personales**. En una auditoría se recogen solo los necesarios para el alcance y se destruyen al terminar. En el aula, el OSINT se hace sobre el dominio ficticio, sobre tu propio rastro o sobre lo que indique el profesorado.

La **defensa** frente al reconocimiento pasivo es reducir lo que se expone: limpiar metadatos antes de publicar, no anunciar versiones, revisar periódicamente qué sale en Shodan y en crt.sh sobre la propia organización.

## 2. Reconocimiento activo: descubrir equipos

| Técnica | Cómo funciona | Cuándo sirve |
|---|---|---|
| **ARP** | Pregunta «¿quién tiene esta IP?» en la red local | Solo en el mismo segmento; muy fiable |
| **ICMP echo** | El ping de siempre | Muchos cortafuegos lo bloquean |
| **TCP SYN/ACK a puertos comunes** | Si responde algo, hay equipo | Cuando ICMP está filtrado |
| **Pasivo en la red** | Escuchar tráfico (ARP, mDNS, DHCP) | Sin enviar nada |

```bash
sudo nmap -sn 192.168.56.0/24          # descubrimiento sin escaneo de puertos
sudo netdiscover -r 192.168.56.0/24    # por ARP
```

## 3. Escaneo de puertos

TCP abre conexiones con un saludo en tres pasos (SYN, SYN/ACK, ACK). Según cómo responda el equipo, un puerto está:

| Estado (Nmap) | Respuesta | Significado |
|---|---|---|
| `open` | SYN/ACK | Hay un servicio escuchando |
| `closed` | RST | El equipo existe pero no hay servicio |
| `filtered` | Nada o ICMP de rechazo | Un cortafuegos se interpone |

{{< ilustra id="ud02-puertos" alt="Qué responde un puerto. Abierto: al SYN contesta SYN/ACK. Cerrado: contesta RST. Filtrado: no contesta nada, porque un cortafuegos se queda el paquete." pie="La respuesta, o el silencio, dice en qué estado está." >}}

| Tipo de escaneo | Opción | Notas |
|---|---|---|
| SYN («medio abierto») | `-sS` | Por defecto con privilegios; no completa la conexión |
| Connect | `-sT` | Completa la conexión; queda en los registros de la aplicación |
| UDP | `-sU` | Lento; imprescindible para DNS, SNMP, NTP |
| Versiones | `-sV` | Pregunta a cada servicio qué es |
| Sistema operativo | `-O` | Deduce el sistema por detalles de la pila TCP/IP |
| Scripts NSE | `-sC` o `--script` | Comprobaciones adicionales: banners, configuraciones, vulnerabilidades conocidas |

```bash
sudo nmap -sS -sV -O -p- --min-rate 1000 192.168.56.43 -oA escaneos/web
```

`-oA` guarda el resultado en tres formatos (normal, XML y *grepable*): la evidencia de la auditoría.

> [!TIP]
> **De menos a más ruido.** Primero qué equipos hay, después los puertos comunes y al final todos los puertos de los que interesan. Ahorras tiempo y se entiende mejor el resultado.

## 4. Enumeración

Enumerar es sacar de cada servicio todo lo que entrega **sin credenciales** o con las del alcance:

| Servicio | Qué se puede enumerar | Herramientas |
|---|---|---|
| SMB (445) | Recursos compartidos, usuarios, políticas de contraseñas | `enum4linux-ng`, `smbclient -L` |
| SNMP (161/UDP) | Configuración completa del equipo si la comunidad es `public` | `snmpwalk` |
| SMTP (25) | Si existen buzones (`VRFY`, `RCPT TO`) | `smtp-user-enum` |
| HTTP/HTTPS | Tecnologías, rutas, ficheros olvidados | `whatweb`, `ffuf` (UD05) |
| FTP (21) | Acceso anónimo, ficheros | cliente `ftp` |
| DNS (53) | Transferencia de zona si está mal configurada | `dig axfr` |

Un **inventario de cuentas** sirve al auditor para la UD04 y al defensor para detectar cuentas que no deberían existir (antiguos empleados, cuentas de prueba).

## 5. De la versión a la vulnerabilidad

Con las versiones de los servicios, el siguiente paso es saber cuáles tienen fallos conocidos:

- **Búsqueda manual**: NVD, avisos del fabricante, [INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos), `searchsploit` (base local de Exploit-DB).
- **Scripts NSE** de la categoría `vuln`.
- **Escáneres de vulnerabilidades**: [Greenbone/OpenVAS](https://greenbone.github.io/docs/latest/), Nessus o Nuclei comparan cientos de comprobaciones y generan un informe.

> [!IMPORTANT]
> Un escáner da **candidatos**, no hallazgos. Muchos deducen la vulnerabilidad por la versión del banner, y las distribuciones como Debian corrigen fallos sin cambiar el número de versión principal (*backporting*). Cada resultado se **verifica** antes de ir al informe.

## 6. El inventario

| IP | Nombre | Sistema | Puerto | Servicio y versión | Cuentas | Vulnerabilidades candidatas | Verificada |
|---|---|---|---|---|---|---|---|
| 192.168.56.43 | web | Debian 13 | 3000/tcp | Node.js (Juice Shop) | cliente de prueba | OWASP (UD05) | Pendiente |

El inventario es el mapa de la auditoría: todo lo que se haga después parte de una fila de esta tabla.

## 7. La huella en el defensor

| Técnica | Qué ve el defensor |
|---|---|
| Escaneo SYN rápido | Alerta de escaneo de puertos en Suricata (reglas ET SCAN) y muchos RST |
| `-sT` y `-sV` | Conexiones completas en los registros de cada servicio |
| Enumeración SMB | Eventos de inicio de sesión anónimo en el registro de seguridad |
| Escáner de vulnerabilidades | Miles de peticiones con firmas conocidas en el registro web |
| Reconocimiento pasivo | **Nada**: por eso hay que reducir lo que se expone |

Si el laboratorio tiene `soc`, cada escaneo de las prácticas debería aparecer en Wazuh. Si no aparece, eso también es un hallazgo.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud02-reconocimiento/ud02-juego/): quiz, parejas y caza de errores.

## Para saber más

{{< recurso tipo="Docs" titulo="Nmap Reference Guide" autor="Nmap Project" url="https://nmap.org/book/man.html" desc="La referencia oficial de opciones y técnicas de escaneo." >}}
{{< recurso tipo="Docs" titulo="OWASP WSTG · Information Gathering" autor="OWASP" url="https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/" desc="Cómo se hace el reconocimiento en una auditoría web profesional." >}}
{{< recurso tipo="Docs" titulo="Greenbone Community Edition" autor="Greenbone" url="https://greenbone.github.io/docs/latest/" desc="Instalación en contenedores y uso del escáner de vulnerabilidades libre." >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Cuál de estas técnicas es de reconocimiento pasivo?"
  options: ["Escaneo SYN de los puertos del servidor", "Consultar crt.sh para ver los certificados emitidos del dominio", "Enumerar recursos SMB", "Lanzar Greenbone"]
  answer: 1
  explain: "crt.sh es un registro público: no se envía nada a los sistemas del objetivo."
- q: "Nmap marca un puerto como `filtered`. ¿Qué significa?"
  options: ["Hay un servicio escuchando", "El equipo no existe", "No llega respuesta o llega un rechazo ICMP: probablemente hay un cortafuegos", "El servicio requiere contraseña"]
  answer: 2
  explain: "`closed` responde con RST; `filtered` no responde o responde un dispositivo intermedio."
- q: "Greenbone avisa de una vulnerabilidad crítica en OpenSSH por la versión del banner, pero el servidor es Debian actualizado. ¿Qué haces?"
  options: ["La pones en el informe como crítica", "La verificas: puede ser un falso positivo por backporting", "La ignoras", "Actualizas tú el servidor"]
  answer: 1
  explain: "Las distribuciones corrigen fallos sin cambiar la versión. Hay que comprobar el aviso de seguridad de Debian para esa versión del paquete."
- q: "¿Por qué el escaneo UDP no se puede omitir?"
  options: ["Porque es el más rápido", "Porque servicios como SNMP o DNS solo escuchan en UDP y pueden exponer mucha información", "Porque es el único que detecta el sistema operativo", "Porque no deja huella"]
  answer: 1
  explain: "Un SNMP con comunidad `public` puede entregar la configuración completa de un equipo."
- q: "¿Qué medida reduce lo que se obtiene con reconocimiento pasivo?"
  options: ["Un IDS en la entrada", "Limpiar los metadatos de los documentos publicados y no exponer versiones", "Cambiar el puerto SSH", "Bloquear el ping"]
  answer: 1
  explain: "El IDS no ve el reconocimiento pasivo, porque no llega nada a la red. La defensa es exponer menos."
{{< /quiz >}}
