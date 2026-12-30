---
title: "UD03 · Teoría"
weight: 1
bookToc: true
---

# UD03 · Tráfico y explotación en laboratorio

## Resumen del tema

Una red en la que el tráfico viaja en claro y los equipos confían en cualquiera que responda a una pregunta ARP es una red en la que alguien del mismo segmento puede **leer y modificar** lo que pasa. Y un servicio sin parchear es una puerta que se abre con una herramienta pública. Esta unidad demuestra ambas cosas en el laboratorio y, sobre todo, enseña a **cerrarlas**.

{{< ra "RA3:c,d,e" >}}

### Objetivos de aprendizaje

- Capturar y filtrar tráfico, y localizar información sensible en protocolos sin cifrar.
- Explicar y reproducir en el laboratorio un ataque de intermediario, y detectarlo.
- Distinguir vulnerabilidad, exploit y payload, y usar un marco de explotación de forma controlada.
- Reconocer técnicas de ingeniería social y de escalada de privilegios y sus contramedidas.

---

## 1. Captura y análisis de tráfico

Para capturar tráfico que no va dirigido a ti hace falta estar **en el camino**: un concentrador (*hub*, ya casi inexistente), un puerto espejo del conmutador (SPAN, lo que usa un IDS), una red Wi-Fi abierta o un ataque de intermediario.

| Herramienta | Uso |
|---|---|
| `tcpdump` | Captura en consola y guarda en `.pcap` |
| **Wireshark** | Análisis gráfico: filtros, seguir flujos, estadísticas |
| `tshark` | Wireshark en consola, para extraer campos |
| **Zeek** | Convierte el tráfico en registros por protocolo (lo usa el defensor) |

Filtros de visualización de Wireshark que más se usan:

| Filtro | Muestra |
|---|---|
| `http.request.method == "POST"` | Envíos de formularios |
| `ftp \|\| telnet \|\| pop \|\| imap` | Protocolos con credenciales en claro |
| `dns` | Qué nombres se resuelven |
| `arp.duplicate-address-detected` | Dos MAC reclamando la misma IP |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Inicios de conexión (escaneos) |

Protocolos que **nunca** deberían usarse sin cifrar: Telnet, FTP, HTTP con formularios, POP3/IMAP/SMTP sin TLS, SNMP v1/v2c, LDAP sin TLS. Su sustituto: SSH, SFTP, HTTPS con HSTS, STARTTLS o puertos implícitos TLS, SNMPv3, LDAPS.

## 2. Ataques de intermediario (MitM)

En un ataque de intermediario el atacante se coloca entre dos extremos que creen hablar directamente. Desde ahí puede **leer** (confidencialidad), **modificar** e **insertar** (integridad) tráfico.

```mermaid
sequenceDiagram
    participant V as Víctima
    participant A as Atacante
    participant P as Puerta de enlace
    A->>V: ARP: la IP de la puerta de enlace está en MI MAC
    A->>P: ARP: la IP de la víctima está en MI MAC
    V->>A: tráfico hacia Internet
    A->>P: lo reenvía (y lo lee o modifica)
```

| Técnica | Qué falsifica | Requisito |
|---|---|---|
| **ARP spoofing** | La tabla ARP de los equipos | Mismo segmento de red |
| **DHCP falso** | Puerta de enlace y DNS que reciben los equipos | Mismo segmento |
| **DNS spoofing** | Las respuestas DNS | Estar en el camino o responder antes |
| **Punto de acceso falso** | La red Wi-Fi entera | Cercanía física (UD06) |
| **Proxy de interceptación** | El tráfico web del propio navegador | Control del navegador (UD05) |

Herramientas: **Ettercap** y **Bettercap** automatizan el envenenamiento ARP y permiten aplicar filtros que modifican el tráfico al vuelo.

### ¿Y HTTPS?

TLS protege contra el intermediario si el cliente **valida el certificado**. Un atacante solo puede presentar uno falso, y el navegador avisa. Por eso las técnicas clásicas intentaban que la víctima no llegara a usar HTTPS (*SSL stripping*), algo que **HSTS** (y la lista de precarga de los navegadores) impide.

### Defensa y detección

| Medida | Contra qué |
|---|---|
| **Cifrado extremo a extremo** (TLS, SSH) con validación de certificados y HSTS | Lectura y modificación aunque haya intermediario |
| **Dynamic ARP Inspection** y **DHCP snooping** en el conmutador | ARP spoofing y DHCP falso |
| **Segmentación** (VLAN) y **802.1X** | Que un equipo cualquiera llegue al segmento |
| **arpwatch**, Zeek, Suricata | Detectar cambios de MAC de la puerta de enlace |
| **DNSSEC**, DNS sobre TLS/HTTPS | Respuestas DNS falsificadas |

## 3. Explotación

| Concepto | Significado |
|---|---|
| **Vulnerabilidad** | El fallo (por ejemplo, un servicio con una puerta trasera introducida en su código fuente) |
| **Exploit** | El código que lo aprovecha |
| **Payload** | Lo que se ejecuta después (una consola, un usuario nuevo…) |
| **Shell inversa / directa** | La consola se conecta hacia el atacante / el atacante se conecta al objetivo |

**Metasploit Framework** organiza exploits, payloads y módulos auxiliares con un flujo común: `search` → `use` → `show options` → `set RHOSTS` → `check` (si el módulo lo permite) → `run`. **Meterpreter** es su payload avanzado. Otras fuentes: Exploit-DB (`searchsploit`) y los avisos de los fabricantes.

Reglas del auditor al explotar:

1. Solo vulnerabilidades del inventario y dentro del alcance.
2. Preferir `check` y módulos que **no** rompen el servicio. Nada de exploits que pueden tumbarlo sin acordarlo.
3. Demostrar el acceso con la **mínima evidencia** (usuario, nombre del equipo, un fichero de prueba) y no leer datos de negocio.
4. Registrar cada acción con su hora en el **registro de actividad** del equipo auditor.

> [!TIP]
> **Apunta mientras trabajas:** hora, orden y resultado. A las dos horas no recordarás qué funcionó, y sin eso no hay informe.

## 4. Ingeniería social y phishing

El RD incluye la ingeniería social en los contenidos. Es la vía de entrada más frecuente en los ataques reales: en el [balance de INCIBE](https://www.incibe.es/incibe/sala-de-prensa) el fraude y el phishing son, año tras año, el grupo más numeroso.

| Técnica | Cómo funciona |
|---|---|
| **Phishing** | Correo que suplanta a alguien de confianza para robar credenciales o instalar malware |
| **Spear phishing** | Phishing dirigido a una persona con datos del reconocimiento |
| **Vishing / smishing** | Por teléfono / SMS |
| **Pretexting** | Una historia creíble («soy de soporte») |
| **Baiting** | Un USB «perdido» |
| **Deepfakes** | Voz o vídeo falsificados del jefe |

En una auditoría, la ingeniería social **solo** se hace si la autorización la incluye expresamente, con plataformas de simulación (como GoPhish) y cuentas preparadas. En este curso el simulacro de phishing se trabaja en [Incidentes, práctica 1.4](https://lorenalresusta.github.io/Incidentes-Seguridad/ud01-prevencion/ud01-practicas/). Aquí se analiza el pretexto y cómo detectarlo: cabeceras del correo, SPF/DKIM/DMARC y verificación por otro canal.

{{< ilustra id="ud06-phishing" alt="Correo falso con las señales marcadas: 1, remitente con un dominio raro; 2, prisa y amenaza; 3, enlace que no lleva a la web del banco; 4, falta el nombre del cliente." pie="Cuatro señales para sospechar antes de pulsar." >}}

## 5. Escalada de privilegios

Tras un primer acceso con un usuario sin privilegios, el atacante busca convertirse en administrador. Las causas casi siempre son de **configuración**:

| Causa (Linux) | Causa (Windows) | Corrección |
|---|---|---|
| Programas con bit **SUID** innecesario | Servicios con rutas sin comillas | Revisar y quitar permisos especiales |
| `sudo` demasiado permisivo | Privilegios de token excesivos | Mínimo privilegio en `sudoers` y grupos |
| Tareas `cron` que ejecutan scripts escribibles | Tareas programadas con permisos débiles | Propietario root y permisos 755/644 |
| Núcleo sin parchear | Parches pendientes | Gestión de parches |
| Contraseñas en ficheros de configuración | Credenciales guardadas | Gestor de secretos |

{{< ilustra id="ud03-escalada" alt="Escalera de privilegios. Un usuario normal aprovecha un fallo de configuración, por ejemplo un sudo demasiado permisivo, y llega a administrador." pie="Casi siempre el peldaño que sobra es un fallo de configuración." >}}

Herramientas de enumeración local como **linPEAS** o **winPEAS** listan estas debilidades. Al defensor le sirven exactamente igual: se pueden pasar como auditoría interna periódica.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud03-explotacion/ud03-juego/): quiz, parejas y caza de errores.

## Para saber más

{{< recurso tipo="Docs" titulo="Metasploit Unleashed" autor="OffSec" url="https://www.offsec.com/metasploit-unleashed/" desc="Curso gratuito del uso de Metasploit, de los mismos creadores de Kali." >}}
{{< recurso tipo="Docs" titulo="Wireshark User's Guide" autor="Wireshark Foundation" url="https://www.wireshark.org/docs/wsug_html_chunked/" desc="Filtros, seguimiento de flujos y estadísticas." >}}
{{< recurso tipo="Docs" titulo="MITRE ATT&CK · Adversary-in-the-Middle (T1557)" autor="MITRE" url="https://attack.mitre.org/techniques/T1557/" desc="Variantes del ataque de intermediario y cómo detectarlas." >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué condición necesita un envenenamiento ARP?"
  options: ["Estar en el mismo segmento de red que las víctimas", "Conocer la contraseña del router", "Que la víctima use Windows", "Estar en Internet"]
  answer: 0
  explain: "ARP solo funciona dentro del segmento local; por eso la segmentación limita mucho este ataque."
- q: "¿Qué medida impide que un intermediario lea una sesión web aunque haya envenenado la red?"
  options: ["Cambiar la MAC del router", "HTTPS con validación de certificado y HSTS", "Desactivar el ping", "Usar contraseñas largas"]
  answer: 1
  explain: "Con TLS bien validado el intermediario solo ve tráfico cifrado; HSTS evita que se fuerce la versión HTTP."
- q: "En Metasploit, ¿qué es el payload?"
  options: ["La vulnerabilidad", "El código que se ejecuta en el objetivo tras explotar el fallo", "El informe", "El escáner"]
  answer: 1
  explain: "El exploit abre la puerta; el payload es lo que se ejecuta una vez dentro."
- q: "Al explotar un servicio en un pentest, ¿qué evidencia es adecuada?"
  options: ["Una copia de la base de datos de clientes", "El usuario, el nombre del equipo y la hora, con la mínima interacción", "Capturas de los correos de la dirección", "Instalar un programa de control remoto permanente"]
  answer: 1
  explain: "Se demuestra el acceso con la mínima evidencia necesaria y sin tocar datos de negocio."
- q: "Un script de `cron` que se ejecuta como root es escribible por cualquier usuario. ¿Qué corrección propones?"
  options: ["Borrar cron", "Dejar el script con propietario root y permisos 755 (o menos)", "Cambiar la contraseña de root", "Instalar un antivirus"]
  answer: 1
  explain: "La causa es el permiso de escritura; corrigiéndolo desaparece la vía de escalada."
{{< /quiz >}}
