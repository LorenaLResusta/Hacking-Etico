---
title: "UD01 · Teoría"
weight: 1
bookToc: true
---

# UD01 · Fundamentos, ética y ley

## Resumen del tema

El **hacking ético** es la evaluación de la seguridad de un sistema usando las mismas técnicas que un atacante, **con autorización** de su responsable, dentro de un **alcance** pactado y con el objetivo de **corregir** lo que se encuentre. Lo que separa una auditoría de un delito no es la técnica, sino el permiso, los límites y el informe.

{{< ra "RA1:a,b,c,d,e,f,g,h,i" >}}

### Objetivos de aprendizaje

- Usar con precisión la terminología de la profesión.
- Distinguir hacking, hacking ético, test de intrusión y hacktivismo, y situar cada uno frente al Código Penal.
- Definir el alcance y las condiciones de una prueba de intrusión y documentar la autorización.
- Relacionar cada ataque con la dimensión de la seguridad que compromete.
- Describir las fases de un ataque y clasificar vulnerabilidades y tipos de ataque.
- Elegir herramientas de monitorización adecuadas al tamaño y la actividad de una organización.

---

## 1. Terminología esencial

| Término | Qué significa | Ejemplo |
|---|---|---|
| **Activo** | Lo que tiene valor para la organización | La base de datos de clientes de MiTienda |
| **Amenaza** | Lo que puede causar daño | Un grupo de ransomware |
| **Vulnerabilidad** | Debilidad que una amenaza puede aprovechar | Un servidor web sin parchear |
| **Exploit** | Código o técnica que aprovecha una vulnerabilidad | Un módulo de Metasploit para ese fallo |
| **Payload** | Lo que se ejecuta tras aprovecharla | Una consola remota |
| **Riesgo** | Probabilidad × impacto | Alto si el servidor está expuesto y guarda datos de pago |
| **Vector de ataque** | Camino por el que llega el ataque | Correo, web, Wi-Fi, USB |
| **Superficie de ataque** | Todos los vectores posibles juntos | Servicios expuestos, personas, proveedores |
| **Día cero (0-day)** | Vulnerabilidad sin parche publicado | El fallo de MOVEit Transfer en 2023 |
| **Falso positivo** | La herramienta avisa de algo que no existe | Un escáner que deduce la versión por un banner falso |

{{< ilustra id="ud01-terminos" alt="Una casa como ejemplo. El activo son las joyas, la amenaza es el ladrón, la vulnerabilidad es la ventana abierta y el exploit es entrar por la ventana. Cerrar la ventana es la corrección." pie="La misma idea en una casa: el parche es cerrar la ventana." >}}

## 2. Hacking, hacking ético, pentesting y hacktivismo

| Actividad | Autorización | Objetivo | Resultado |
|---|---|---|---|
| **Hacking** (sentido original) | Sobre lo propio | Entender cómo funciona algo y hacer que haga lo inesperado | Conocimiento |
| **Ciberdelito** | No | Beneficio, daño o espionaje | Víctimas |
| **Hacking ético** | Sí, por escrito | Mejorar la seguridad | Informe y corrección |
| **Test de intrusión (pentest)** | Sí, con alcance cerrado | Demostrar hasta dónde llega un atacante en un tiempo dado | Informe técnico y ejecutivo |
| **Auditoría de vulnerabilidades** | Sí | Inventariar fallos sin explotarlos | Lista priorizada |
| **Red team** | Sí, con conocimiento solo de la dirección | Medir la detección y la respuesta | Informe de detección |
| **Hacktivismo** | No | Causa política o social | Sigue siendo delito, aunque la causa parezca justa |
| **Bug bounty** | Sí, según las reglas públicas del programa | Recompensa por fallos | Informe al fabricante |

> [!IMPORTANT]
> Las «buenas intenciones» no sustituyen a la autorización. Quien entra sin permiso en un sistema para «avisar de que es inseguro» comete el mismo delito que quien entra para robar, aunque el juez pueda valorar la intención.

## 3. El marco legal

| Norma | Qué castiga o regula |
|---|---|
| Código Penal, **art. 197.1** | Apoderarse de mensajes o interceptar comunicaciones ajenas |
| **Art. 197 bis** | Acceder sin autorización a un sistema vulnerando sus medidas de seguridad, o interceptar transmisiones no públicas |
| **Art. 197 ter** | Producir, adquirir o facilitar programas o contraseñas **con la intención** de cometer los delitos anteriores |
| **Art. 264 a 264 quater** | Borrar, dañar o hacer inaccesibles datos o sistemas ajenos (incluida la denegación de servicio) |
| **RGPD y LOPDGDD** | Los datos personales que se vean durante una auditoría siguen protegidos |
| **Directiva 2013/40/UE** | Armoniza estos delitos en la UE |

El 197 ter es la razón por la que en este módulo las herramientas se usan **en el laboratorio y con un fin docente** documentado: su intención es la defensa. La [UD03 de Normativa](https://lorenalresusta.github.io/Normativa-Seguridad/ud03-penal/ud03-teoria/) explica estos delitos desde el lado de la empresa.

### La divulgación responsable

Si encuentras un fallo **fuera** de un encargo (por casualidad, sin buscarlo), lo correcto es **no explotarlo**, guardar solo lo imprescindible y avisar al responsable o, si no responde, a [INCIBE-CERT](https://www.incibe.es/incibe-cert/), que coordina la comunicación. Muchas organizaciones publican un fichero [`security.txt`](https://securitytxt.org/) con su contacto de seguridad.

## 4. Alcance y condiciones de una prueba

Ningún test de intrusión empieza sin un documento firmado por **quien tiene poder** sobre los sistemas (no basta con el técnico que te ha llamado). Debe recoger:

| Elemento | Preguntas que responde |
|---|---|
| **Partes** | ¿Quién encarga, quién audita, quién firma? ¿Hay sistemas de terceros (nube, hosting) que también deben autorizar? |
| **Alcance** | ¿Qué IP, dominios, aplicaciones y personas? ¿Qué queda **fuera**? |
| **Tipo** | Caja negra, gris o blanca; interna o externa |
| **Técnicas permitidas** | ¿Explotación sí o no? ¿Ingeniería social? ¿Denegación de servicio? (casi nunca) |
| **Ventana** | Fechas y horas; quién debe saberlo (y quién no, en un ejercicio de equipo rojo) |
| **Contactos** | Teléfono 24 h para parar la prueba si algo se rompe |
| **Datos** | Qué se hace con lo que se vea, cuánto se guarda y cómo se destruye |
| **Hallazgos críticos** | A quién se avisa en el momento si aparece algo muy grave |

### Caja negra, gris y blanca

| Tipo | Qué sabe el auditor | Ventaja | Inconveniente |
|---|---|---|---|
| **Negra** | Solo el nombre o un rango | Simula un atacante externo real | Gasta tiempo en reconocimiento; deja zonas sin ver |
| **Gris** | Algunas credenciales y la arquitectura | Equilibrio entre realismo y cobertura | — |
| **Blanca** | Todo: código, configuración, diagramas | Máxima cobertura | Menos realista |

{{< ilustra id="ud01-cajas" alt="Tres tipos de prueba según lo que sabe quien la hace. Caja negra: solo el nombre de la empresa. Gris: además, una cuenta de usuario. Blanca: además, planos y código." pie="Cuanto más clara la caja, más información se tiene al empezar." >}}

> [!WARNING]
> **Sin autorización por escrito, no se toca nada.** Ni «solo un escaneo», ni con buena intención. Practica en tu laboratorio o en máquinas creadas para ello.

## 5. Los elementos esenciales de la seguridad

| Dimensión | Pregunta | Ataque que la rompe |
|---|---|---|
| **Confidencialidad** | ¿Solo lo ve quien debe? | Interceptar tráfico, robar una base de datos |
| **Integridad** | ¿Está como debe estar? | Modificar un precio en la petición, insertar tráfico |
| **Disponibilidad** | ¿Funciona cuando se necesita? | Denegación de servicio, ransomware |
| **Autenticidad** | ¿Es quien dice ser? | Suplantar un punto de acceso, robar una cookie de sesión |

A estas se añade a menudo la **trazabilidad** (saber quién hizo qué), que es la que permite investigar después.

## 6. Las fases de un ataque

```mermaid
flowchart LR
    R[1 Reconocimiento<br/>pasivo] --> E[2 Escaneo y<br/>enumeración]
    E --> X[3 Obtener<br/>acceso]
    X --> M[4 Mantener<br/>acceso]
    M --> B[5 Borrar<br/>huellas]
    B -. en un pentest esta fase<br/>se sustituye por .-> I[5 Informe]
```

| Fase | Atacante | Auditor ético | Unidad |
|---|---|---|---|
| Reconocimiento | Busca todo lo público | Igual, solo sobre el alcance | UD02 |
| Escaneo | Puertos, servicios, versiones | Igual, documentado | UD02 |
| Acceso | Explota | Explota lo justo para **demostrar** | UD03, UD05, UD06 |
| Mantener acceso | Puertas traseras | Demuestra que sería posible y **lo retira** | UD04 |
| Borrar huellas | Elimina registros | **No borra nada**: comprueba si quedaron registros | UD04 |

Modelos más detallados: la **Cyber Kill Chain** de Lockheed Martin (7 pasos) y la matriz **[MITRE ATT&CK](https://attack.mitre.org/)**, que cataloga tácticas (el *para qué*) y técnicas (el *cómo*) observadas en ataques reales. Las metodologías profesionales son **PTES**, **OSSTMM**, la **OWASP WSTG** para web y la **NIST SP 800-115**.

## 7. Tipos de vulnerabilidades

| Origen | Ejemplos |
|---|---|
| **Diseño** | Protocolo sin cifrado (Telnet, FTP), autenticación por un solo factor |
| **Implementación** | Desbordamiento de búfer, inyección SQL, deserialización insegura |
| **Configuración** | Credenciales por defecto, servicios innecesarios, permisos amplios |
| **Humana** | Contraseñas reutilizadas, phishing |
| **Física** | Puertos USB abiertos, equipos sin bloqueo |

Para hablar el mismo idioma se usan tres catálogos:

- **CVE** (*Common Vulnerabilities and Exposures*): identificador de un fallo concreto en un producto concreto, por ejemplo `CVE-2021-44228` (Log4Shell). Se consulta en [NVD](https://nvd.nist.gov/) o [cve.org](https://www.cve.org/).
- **CWE** (*Common Weakness Enumeration*): el **tipo** de error. Log4Shell es un caso de CWE-917 (inyección en lenguaje de expresiones).
- **CVSS** (*Common Vulnerability Scoring System*): puntuación de 0 a 10. La versión **4.0** (2023) separa la puntuación base, la de amenaza y la del entorno. Se calcula en la [calculadora de FIRST](https://www.first.org/cvss/calculator/4.0).

Además, el catálogo **KEV** de CISA lista las vulnerabilidades que **se están explotando de verdad**: un CVSS 7 en KEV suele ser más urgente que un 9 que nadie usa.

## 8. Tipos de ataque

| Familia | Ejemplos | Dimensión afectada |
|---|---|---|
| **Interceptación** | Captura de tráfico, intermediario (MitM) | Confidencialidad |
| **Modificación** | Manipulación de peticiones, inyección de tráfico | Integridad |
| **Interrupción** | Denegación de servicio, ransomware | Disponibilidad |
| **Fabricación / suplantación** | Spoofing de ARP, DNS o IP, puntos de acceso falsos | Autenticidad |
| **Contra contraseñas** | Diccionario, fuerza bruta, credential stuffing | Confidencialidad |
| **Ingeniería social** | Phishing, vishing, pretexting | Todas |
| **Contra aplicaciones** | Inyección, XSS, control de acceso roto | Todas |
| **Cadena de suministro** | Librería o actualización comprometida | Todas |

## 9. ClearNet, Deep Web, Dark Web y darknets

- **ClearNet**: lo que indexan los buscadores.
- **Deep Web**: lo que no se indexa (correo, intranets, bases de datos tras un formulario). Es la mayor parte de la web y no tiene nada de oscuro.
- **Darknet**: red superpuesta a Internet que exige software específico y oculta quién publica y quién consulta. Ejemplos: **Tor** (servicios `.onion` y enrutamiento en capas), **I2P**, **Freenet** (almacenamiento distribuido y anónimo) y **ZeroNet** (webs servidas entre pares; sin desarrollo activo desde hace años).
- **Dark Web**: el contenido publicado en las darknets.

A un equipo de seguridad le interesan porque ahí se publican **filtraciones** y se venden **accesos**: los servicios de *threat intelligence* las vigilan para avisar a sus clientes. En el aula solo se instala Tor Browser para entender su funcionamiento; **no se navega** por mercados ni foros.

{{< ilustra id="ud01-iceberg" alt="Un iceberg. Lo que asoma es la ClearNet, lo que encuentran los buscadores. Bajo el agua está la Deep Web, lo que no se indexa: correo, intranet, banco. En el fondo, una parte pequeña es la Dark Web, que necesita programas como Tor." pie="Tu correo está en la Deep Web: no indexado no quiere decir oscuro." >}}

## 10. Herramientas de monitorización según la organización

Detectar vulnerabilidades no es una foto: es vigilar de forma continua.

| Tipo | Qué hace | Libres | Comerciales |
|---|---|---|---|
| **Escáner de vulnerabilidades** | Compara servicios y versiones con bases de CVE | Greenbone/OpenVAS, Nuclei, Trivy (contenedores) | Nessus, Qualys, Rapid7 InsightVM |
| **IDS/IPS de red** | Detecta patrones de ataque en el tráfico | Suricata, Snort, Zeek | Cisco Secure IPS |
| **HIDS / EDR** | Vigila el equipo: ficheros, procesos, registro | Wazuh, OSSEC | Microsoft Defender for Endpoint, CrowdStrike |
| **SIEM** | Reúne y correlaciona registros | Wazuh, Security Onion, Elastic | Splunk, Microsoft Sentinel |
| **Supervisión de disponibilidad** | Comprueba que los servicios responden | Zabbix, Uptime Kuma | Datadog |
| **Superficie externa (EASM)** | Lo que ve un atacante desde fuera | Shodan, Censys (consulta) | — |

| Organización | Propuesta razonable |
|---|---|
| Autónomo o micropyme | Antivirus gestionado, actualizaciones automáticas, copias, aviso de filtraciones; el servicio [Protege tu empresa de INCIBE](https://www.incibe.es/empresas) |
| Pyme como MiTienda | Wazuh (HIDS + SIEM), Greenbone mensual, Suricata en la entrada, Uptime Kuma |
| Gran empresa o sector crítico | SOC 24/7 propio o contratado, EDR, SIEM comercial, escaneo continuo, red team anual |
| Administración pública | Lo que exige el ENS según su categoría, con las herramientas del CCN-CERT |

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud01-fundamentos/ud01-juego/): quiz, parejas y caza de errores.

## Para saber más

{{< recurso tipo="Docs" titulo="MITRE ATT&CK" autor="MITRE" url="https://attack.mitre.org/" desc="La matriz de tácticas y técnicas que usan los atacantes reales, con ejemplos y formas de detectarlas." >}}
{{< recurso tipo="Docs" titulo="NIST SP 800-115 · Technical Guide to Information Security Testing and Assessment" autor="NIST" url="https://csrc.nist.gov/pubs/sp/800/115/final" desc="La guía clásica de cómo planificar y ejecutar una evaluación técnica de seguridad." >}}
{{< recurso tipo="Docs" titulo="Calculadora CVSS 4.0" autor="FIRST" url="https://www.first.org/cvss/calculator/4.0" desc="Para calcular y entender la puntuación de una vulnerabilidad." >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué convierte una prueba de intrusión en legal?"
  options: ["Usar herramientas comerciales", "Tener autorización por escrito de quien puede darla y respetar el alcance", "No causar daños", "Avisar después del fallo encontrado"]
  answer: 1
  explain: "El artículo 197 bis castiga el acceso **sin autorización**. Sin papel firmado por quien tiene poder sobre el sistema, la prueba es un delito, aunque no se rompa nada."
- q: "Un técnico de sistemas de una empresa te pide por WhatsApp que pruebes su servidor web. ¿Qué haces?"
  options: ["Empiezo, porque es el técnico", "Pido una autorización escrita firmada por la dirección que defina alcance y fechas", "Lo hago solo de noche para no molestar", "Escaneo solo los puertos, que no es delito"]
  answer: 1
  explain: "El técnico puede no tener poder para autorizar, y además hay que fijar el alcance, las fechas y el contacto de emergencia."
- q: "¿Qué identifica un CWE?"
  options: ["Un fallo concreto en un producto y versión", "El tipo de error de programación o configuración", "La puntuación de gravedad", "El exploit público"]
  answer: 1
  explain: "El CVE es el fallo concreto; el CWE, su categoría (por ejemplo, CWE-89 inyección SQL); el CVSS, su gravedad."
- q: "Una vulnerabilidad con CVSS 7,5 aparece en el catálogo KEV de CISA y otra tiene CVSS 9,1 sin explotación conocida. ¿Cuál priorizas?"
  options: ["La de 9,1, siempre", "La de 7,5, porque se está explotando de verdad, salvo que el contexto diga otra cosa", "Ninguna", "Las dos a la vez sin orden"]
  answer: 1
  explain: "La explotación activa aumenta mucho la probabilidad. CVSS mide gravedad técnica; el riesgo real depende también de la amenaza y del entorno."
- q: "En un test de intrusión, ¿qué se hace en la fase que un atacante dedica a borrar huellas?"
  options: ["Borrar los registros igual que el atacante", "Comprobar qué quedó registrado y redactar el informe", "Reiniciar los servidores", "Nada"]
  answer: 1
  explain: "El auditor no destruye evidencias. Ver qué registros quedaron (y cuáles no) es un hallazgo valioso para el equipo azul."
{{< /quiz >}}
