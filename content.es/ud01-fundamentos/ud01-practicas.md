---
title: "UD01 · Prácticas"
weight: 2
bookToc: true
---

# UD01 · Prácticas

{{< ra "RA1:a,b,c,d,e,f,g,h,i" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [1.1 ¿Legal o delito?](#práctica-11--legal-o-delito) | Guiada | ●○○ | 2 | RA1: b |
| [1.2 La carta de autorización de MiTienda](#práctica-12--la-carta-de-autorización-de-mitienda) | Proyecto | ●●○ | 3 | RA1: c |
| [1.3 Del CVE al riesgo](#práctica-13--del-cve-al-riesgo) | Guiada | ●●○ | 2,5 | RA1: d, f, h |
| [1.4 Un ataque real con ATT&CK](#práctica-14--un-ataque-real-con-attck) | Autónoma | ●●○ | 2,5 | RA1: a, e, g |
| [1.5 ¿Qué monitorización necesita cada organización?](#práctica-15--qué-monitorización-necesita-cada-organización) | Autónoma | ●○○ | 2 | RA1: i |
| **Total** | | | **12 h** | |

---

## Práctica 1.1 · ¿Legal o delito?

{{< practica num="1.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA1: b" entorno="Código Penal (BOE) · debate" entrega="no" >}}

#### Objetivo

Reconocer dónde está la frontera legal antes de tocar ninguna herramienta, y firmar el compromiso del laboratorio sabiendo lo que se firma.

#### Desarrollo

1. Lee los artículos 197, 197 bis, 197 ter y 264 del [Código Penal consolidado](https://www.boe.es/buscar/act.php?id=BOE-A-1995-25444). Subraya en cada uno **la acción** que castiga y **la condición** (sin autorización, vulnerando medidas de seguridad, con intención de…).
2. En grupos de tres, decidid si cada situación es legal, delito o depende, y **de qué depende**:

    | # | Situación |
    |---|---|
    | 1 | Escaneas los puertos del router de tu casa, que es tuyo |
    | 2 | Escaneas la IP pública del instituto «para ver si es segura» |
    | 3 | Encuentras por casualidad que una web muestra los pedidos de otros clientes al cambiar un número en la URL |
    | 4 | Pruebas contraseñas en la cuenta de Instagram de un amigo que «te ha dado permiso» por voz |
    | 5 | Participas en el programa de bug bounty público de una empresa respetando sus reglas |
    | 6 | Te conectas a la Wi-Fi abierta de una cafetería y capturas el tráfico de otros clientes |
    | 7 | Descargas Metasploit en tu portátil personal |
    | 8 | Vendes en un foro un acceso a la VPN de una empresa |
    | 9 | La empresa te contrata para un pentest de su web y, ya dentro, ves que el servidor de correo es vulnerable y lo pruebas también |

3. Puesta en común: el profesorado da la respuesta razonada de cada caso. Fíjate en las del **3** (qué hacer: no seguir, avisar) y el **9** (fuera del alcance aunque sea el mismo cliente).
4. Lee y firma el [compromiso del laboratorio](/guia/entorno/#5-compromiso-del-laboratorio).

#### Comprobación

- [ ] Sabes explicar por qué el caso 7 no es delito y el 8 sí (artículo 197 ter: la **intención**).
- [ ] Sabes qué hacer si encuentras un fallo sin buscarlo (divulgación responsable).

---

## Práctica 1.2 · La carta de autorización de MiTienda

{{< practica num="1.2" tipo="Proyecto" duracion="3 h" nivel="2" ra="RA1: c" entorno="Markdown · GitHub" entrega="autorizacion/carta.md" >}}

{{< ilustra id="ud01-p-alcance" alt="Una autorización marca qué entra y qué no. Dentro: la web de pruebas y el servidor de laboratorio, de lunes a viernes. Fuera: el proveedor de pagos y los correos personales." pie="Lo que no está dentro del recuadro no se toca. El contenido es un ejemplo." >}}

#### Objetivo

Redactar la autorización y las reglas de enfrentamiento de la auditoría del proyecto, con alcance, exclusiones, ventana y contactos.

#### Enunciado

1. Crea el repositorio privado del equipo `auditoria-mitienda-<equipo>` y da acceso al profesorado.
2. A partir de la tabla del [proyecto](/guia/proyecto/) y del apartado 4 de la teoría, redacta `autorizacion/carta.md` con: partes y firmantes, alcance (IP y servicios), **lo que queda fuera** (explícito), tipo de prueba, técnicas permitidas y prohibidas, ventana horaria, contacto de emergencia, tratamiento de los datos vistos y qué se hace ante un hallazgo crítico.
3. Añade un apartado de **condiciones de parada**: qué situaciones obligan a detener la prueba (por ejemplo, un servicio que deja de responder o datos personales reales).
4. Intercambiad las cartas entre equipos y buscad **un hueco** en la del otro equipo (una IP ambigua, una técnica sin decir, un firmante sin poder).

#### Comprobación

- [ ] Un tercero que lea la carta sabe exactamente qué IP se pueden probar y cuáles no.
- [ ] La denegación de servicio está expresamente excluida.
- [ ] Hay un teléfono o canal para parar la prueba.
- [ ] Firma alguien con poder sobre los sistemas (en el laboratorio, el profesorado como «dirección»).

#### Errores habituales

- **«Toda la red de MiTienda».** Un alcance así incluye sistemas del proveedor de hosting, que no ha autorizado nada.
- **Olvidar la nube.** Si la tienda está en un proveedor externo, sus condiciones de uso también cuentan.

---

## Práctica 1.3 · Del CVE al riesgo

{{< practica num="1.3" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA1: d, f, h" entorno="NVD · CISA KEV · calculadora CVSS 4.0" entrega="cve/fichas.md" >}}

#### Objetivo

Leer una vulnerabilidad publicada, clasificarla (CWE y dimensión afectada) y estimar su riesgo para una organización concreta.

#### Desarrollo

1. Busca en [NVD](https://nvd.nist.gov/) estas tres vulnerabilidades: `CVE-2014-0160` (Heartbleed), `CVE-2021-44228` (Log4Shell) y `CVE-2023-34362` (MOVEit Transfer).
2. Para cada una, completa una ficha:

    | Campo | Qué poner |
    |---|---|
    | Producto y versiones afectadas | |
    | CWE | Número y nombre |
    | Dimensión afectada | Confidencialidad, integridad, disponibilidad, autenticidad |
    | CVSS publicado | Puntuación y vector |
    | ¿En el catálogo KEV? | [Catálogo KEV de CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
    | Corrección | Versión parcheada o mitigación |

3. Ahora imagina que MiTienda usa cada producto. Con la [calculadora CVSS 4.0](https://www.first.org/cvss/calculator/4.0), ajusta las métricas de **entorno** (por ejemplo, si el servicio solo es accesible desde la intranet) y compara la puntuación.
4. Ordena las tres por prioridad para MiTienda y justifica el orden en tres líneas.

#### Comprobación

- [ ] Cada ficha distingue CVE (el fallo), CWE (el tipo) y CVSS (la gravedad).
- [ ] La puntuación de entorno cambia de forma razonada respecto a la base.

---

## Práctica 1.4 · Un ataque real con ATT&CK

{{< practica num="1.4" tipo="Autónoma" duracion="2,5 h" nivel="2" ra="RA1: a, e, g" entorno="MITRE ATT&CK Navigator" entrega="attck/informe.md + capa .json" >}}

#### Objetivo

Reconstruir las fases de un ataque real publicado y clasificar sus técnicas con la terminología de la profesión.

#### Enunciado

1. Elige un informe público de un ataque: por ejemplo, el aviso conjunto de CISA sobre [LockBit 3.0](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-075a) o cualquier otro que proponga el profesorado.
2. Ordena lo que hizo el atacante en las **cinco fases** de la teoría y en las tácticas de ATT&CK.
3. En [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) crea una capa con las técnicas usadas y expórtala en JSON.
4. Para cada técnica indica el **tipo de ataque** (tabla 8 de la teoría), la **dimensión** que compromete y **una medida** que la habría cortado.
5. Termina con un glosario de 10 términos del informe explicados con tus palabras.

#### Comprobación

- [ ] Cada técnica lleva su identificador (por ejemplo, `T1566 Phishing`).
- [ ] Para cada fase hay al menos una medida defensiva concreta.

---

## Práctica 1.5 · ¿Qué monitorización necesita cada organización?

{{< practica num="1.5" tipo="Autónoma" duracion="2 h" nivel="1" ra="RA1: i" entorno="Documentación de fabricantes · hoja de cálculo" entrega="monitorizacion/comparativa.md" >}}

#### Objetivo

Elegir herramientas de monitorización y detección de vulnerabilidades adecuadas a tres organizaciones distintas y justificar la elección.

#### Enunciado

Propón el conjunto de herramientas para:

| Organización | Datos |
|---|---|
| Gestoría de 6 personas | Un servidor de ficheros, portátiles Windows, sin informático propio |
| MiTienda | 45 personas, tienda en línea, almacén, un técnico de sistemas |
| Hospital comarcal | 900 personas, sistemas clínicos, obligado por el ENS (categoría alta) |

Para cada una: qué detectaría cada herramienta, coste aproximado (licencia y horas de personal), quién vigila las alertas y qué pasa un domingo a las 3 de la madrugada. Incluye al menos una herramienta libre y una comercial por categoría.

#### Comprobación

- [ ] La gestoría no acaba con un SIEM que nadie va a mirar.
- [ ] El hospital cumple lo que pide el ENS (supervisión continua).
- [ ] Cada propuesta indica quién responde a las alertas.
