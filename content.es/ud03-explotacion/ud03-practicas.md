---
title: "UD03 · Prácticas"
weight: 2
bookToc: true
---

# UD03 · Prácticas

{{< ra "RA3:c,d,e" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [3.1 Lo que viaja en claro](#práctica-31--lo-que-viaja-en-claro) | Guiada | ●○○ | 3 | RA3: c |
| [3.2 Intermediario en el laboratorio y su detección](#práctica-32--intermediario-en-el-laboratorio-y-su-detección) | Guiada | ●●○ | 3,5 | RA3: d |
| [3.3 Explotar un servicio de `meta`](#práctica-33--explotar-un-servicio-de-meta) | Guiada | ●●○ | 3 | RA3: e |
| [3.4 Escalada de privilegios en `meta`](#práctica-34--escalada-de-privilegios-en-meta) | Autónoma | ●●● | 3 | RA3: e |
| [3.5 Hallazgos de red y sistemas de MiTienda](#práctica-35--hallazgos-de-red-y-sistemas-de-mitienda) | Proyecto | ●●○ | 2,5 | RA3: c, d, e |
| **Total** | | | **15 h** | |

---

## Práctica 3.1 · Lo que viaja en claro

{{< practica num="3.1" tipo="Guiada" duracion="3 h" nivel="1" ra="RA3: c" entorno="kali, web · tcpdump, Wireshark" entrega="trafico/informe.md + capturas .pcap" >}}

#### Objetivo

Capturar tráfico del laboratorio y localizar información sensible en protocolos sin cifrar.

#### Desarrollo

1. En `web`, instala temporalmente un servidor FTP (`vsftpd`) con un usuario de prueba `prueba` y una contraseña inventada para la práctica.
2. En `kali` inicia la captura en la interfaz del laboratorio:

    ```bash
    sudo tcpdump -i eth1 -w trafico/claro.pcap host 192.168.56.43
    ```

3. Desde `kali`, conéctate por FTP con ese usuario, inicia sesión en DVWA (`http://192.168.56.43:8080`) y en Juice Shop. Para la captura.
4. Abre el `.pcap` en Wireshark. Con los filtros de la teoría localiza: la contraseña FTP, el formulario de DVWA y la cookie de sesión. Usa *Seguir → flujo TCP*.
5. Repite con SFTP (`sftp prueba@192.168.56.43`). ¿Qué ves ahora?

#### Defensa

Propón para MiTienda la sustitución de cada protocolo en claro y cómo comprobar que ya no queda ninguno (por ejemplo, una regla de Suricata o una consulta en Zeek que avise de FTP o HTTP con formularios).

#### Comprobación

- [ ] Localizas las credenciales FTP y la cookie de DVWA en la captura.
- [ ] Explicas por qué SFTP no las muestra.
- [ ] Desinstalas `vsftpd` de `web` al acabar.

---

## Práctica 3.2 · Intermediario en el laboratorio y su detección

{{< practica num="3.2" tipo="Guiada" duracion="3,5 h" nivel="2" ra="RA3: d" entorno="kali, web, puente · Ettercap o Bettercap · arpwatch" entrega="mitm/informe.md" >}}

#### Objetivo

Comprobar en el laboratorio que un equipo del mismo segmento puede leer, insertar y modificar el tráfico entre otros dos, y detectarlo.

#### Desarrollo

1. **Defensor primero.** En `puente`, instala `arpwatch` en la interfaz del laboratorio y anota la tabla ARP (`ip neigh`).
2. En `puente`, deja un bucle que consulte una página HTTP de DVWA cada pocos segundos:

    ```bash
    while true; do curl -s http://192.168.56.43:8080/login.php >/dev/null; sleep 5; done
    ```

3. En `kali`, con **Ettercap** (interfaz gráfica) o **Bettercap**, selecciona como objetivos **solo** `192.168.56.42` y `192.168.56.43` y activa el envenenamiento ARP. Sigue la guía de la herramienta que indique el profesorado.
4. **Leer.** Comprueba en Wireshark, en `kali`, que ves las peticiones de `puente` a `web`.
5. **Modificar e insertar.** Con la función de filtros o *caplets* de la herramienta, cambia una palabra de la respuesta HTML que recibe `puente` (por ejemplo, el título de la página) y comprueba el cambio con `curl` en `puente`.
6. **Detectar.** Mira en `puente` la tabla ARP y los avisos de `arpwatch` (`journalctl -u arpwatch`). Si hay `soc`, busca la alerta.
7. Detén el ataque y comprueba que las tablas ARP se recuperan.
8. Repite el paso 2 con HTTPS (el profesorado prepara un proxy TLS delante de DVWA con un certificado de la CA del laboratorio). ¿Qué puedes leer ahora? ¿Y modificar?

#### Defensa

Explica qué haría un conmutador gestionable con Dynamic ARP Inspection y cómo encaja 802.1X. Indica qué control del ENS o de ISO 27001 cubre la segmentación.

#### Comprobación

- [ ] Demuestras lectura, modificación y detección con capturas y horas.
- [ ] El ataque se limitó a las dos IP del alcance.

---

## Práctica 3.3 · Explotar un servicio de `meta`

{{< practica num="3.3" tipo="Guiada" duracion="3 h" nivel="2" ra="RA3: e" entorno="kali → meta (zona expuesta temporal) · Metasploit Framework" entrega="explotacion/H-xx.md" >}}

#### Objetivo

Confirmar que una vulnerabilidad del inventario es explotable, con la mínima evidencia, y documentarla como hallazgo.

#### Desarrollo

1. Partiendo de la práctica 2.4, elige con el profesorado un servicio de `meta` con exploit público en Metasploit. El ejemplo clásico es **vsftpd 2.3.4** (CVE-2011-2523), una versión cuyo código fuente fue alterado en 2011 para incluir una puerta trasera.
2. Instantánea de `meta` antes de empezar.
3. En `msfconsole`: busca el módulo por el nombre del servicio, cárgalo, revisa sus opciones y fija `RHOSTS 192.168.56.41`. Si el módulo tiene `check`, úsalo primero.
4. Ejecuta el módulo y, en la consola obtenida, recoge **solo** `id`, `hostname` y la fecha. Sal.
5. Comprueba en `meta` qué quedó en los registros del sistema.

#### Defensa

Redacta el hallazgo con la plantilla del informe: descripción, CVE, CVSS, evidencia mínima, impacto para MiTienda, **corrección** (actualizar o retirar el servicio, cortafuegos) y **detección** (firma de Suricata, conexiones salientes inesperadas).

#### Comprobación

- [ ] La evidencia no incluye datos que no hacían falta.
- [ ] El registro de actividad tiene la hora de inicio y fin.
- [ ] `meta` se restaura a la instantánea y vuelve a la intranet.

---

## Práctica 3.4 · Escalada de privilegios en `meta`

{{< practica num="3.4" tipo="Autónoma" duracion="3 h" nivel="3" ra="RA3: e" entorno="meta (usuario sin privilegios) · linPEAS" entrega="escalada/H-xx.md" >}}

#### Objetivo

Identificar debilidades de configuración que permiten pasar de un usuario normal a administrador y proponer su corrección.

#### Enunciado

1. El profesorado te da una cuenta sin privilegios en `meta` (o usas la de la práctica 2.3 si apareció una contraseña débil).
2. Pasa `linPEAS` (copiado desde `kali`, `meta` no tiene Internet) y guarda su salida.
3. Elige **dos** debilidades señaladas (SUID innecesario, `sudo` permisivo, núcleo antiguo, credenciales en ficheros…) y explica, con la documentación de [GTFOBins](https://gtfobins.github.io/) o del CVE, **por qué** permiten escalar.
4. Comprueba una de ellas en el laboratorio con el profesorado delante.
5. Para cada una, escribe la **corrección exacta** (comando o cambio de configuración) y verifica en una copia de `meta` que, aplicada, la vía desaparece.

#### Comprobación

- [ ] Cada debilidad tiene causa, evidencia y corrección verificada.
- [ ] El informe distingue lo comprobado de lo que solo señala la herramienta.

---

## Práctica 3.5 · Hallazgos de red y sistemas de MiTienda

{{< practica num="3.5" tipo="Proyecto" duracion="2,5 h" nivel="2" ra="RA3: c, d, e" entorno="Markdown · resultados de 3.1-3.4" entrega="hallazgos/H-01.md … H-0n.md" >}}

#### Enunciado

Convertid lo encontrado en hallazgos del proyecto con la plantilla del informe. Para cada uno, el **CVSS 4.0** con su vector y una **prioridad** para MiTienda. Añadid una tabla resumen y una propuesta de **retest** (cómo comprobaréis que la corrección funciona).

#### Comprobación

- [ ] Cada hallazgo es reproducible por otra persona a partir del texto.
- [ ] Ningún hallazgo incluye contraseñas reales ni datos fuera del laboratorio.
