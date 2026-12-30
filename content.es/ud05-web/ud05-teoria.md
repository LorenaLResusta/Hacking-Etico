---
title: "UD05 · Teoría"
weight: 1
bookToc: true
---

# UD05 · Auditoría de aplicaciones web

## Resumen del tema

Auditar una aplicación web es entender cómo conversan el navegador y el servidor y buscar dónde esa conversación **se puede manipular**: datos que el servidor confía sin comprobar, controles de acceso que se saltan cambiando un número, formularios que acaban ejecutándose en la base de datos. La referencia profesional es la [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) y la lista de riesgos **OWASP Top 10**.

{{< ra "RA5:a,b,c,d,e,f" >}}

### Objetivos de aprendizaje

- Identificar los sistemas de autenticación web y sus debilidades.
- Inventariar los equipos, servicios y tecnologías que sirven una aplicación web.
- Analizar el flujo de peticiones y respuestas con un proxy de interceptación.
- Buscar manualmente las vulnerabilidades más habituales y explotarlas en el laboratorio.
- Usar herramientas de búsqueda y explotación de vulnerabilidades web.

---

## 1. Cómo conversan navegador y servidor

HTTP es **sin estado**: cada petición es independiente. Para «recordar» que has iniciado sesión se usan las **cookies de sesión**. Una petición tiene método (GET, POST…), ruta, cabeceras y, a veces, cuerpo; la respuesta tiene código de estado, cabeceras y cuerpo.

| Dónde entran datos del usuario | Ejemplo |
|---|---|
| Parámetros de la URL | `?id=42` |
| Cuerpo de un POST | Formularios |
| Cabeceras | `Cookie`, `User-Agent`, `Referer` |
| Rutas | `/pedido/42` |

**La regla de oro:** todo lo que viene del cliente es manipulable. El servidor nunca debe confiar en ello sin validarlo.

{{< ilustra id="ud01-http" alt="Una petición y su respuesta. La petición lleva el método y la ruta, GET /index.php, y la cabecera Host. La respuesta lleva el código 200 OK, la cabecera Content-Type y el cuerpo con el HTML." pie="La petición dice qué se quiere y a quién; la respuesta dice cómo ha ido y trae el contenido." >}}

## 2. Autenticación y sesiones

| Mecanismo | Cómo funciona | Debilidades típicas |
|---|---|---|
| **Usuario y contraseña + cookie de sesión** | El servidor emite un identificador de sesión | Cookie sin `HttpOnly`/`Secure`, sesión que no caduca, identificador predecible |
| **Tokens JWT** | Token firmado que lleva los datos | Firma mal validada, `alg: none`, secreto débil, sin caducidad |
| **OAuth 2 / OpenID Connect** | Delegación a un proveedor | Redirecciones abiertas, `state` ausente |
| **Claves de API** | Cadena fija por cliente | En el código del cliente, sin rotación |
| **Segundo factor (MFA)** | Algo que tienes además de la contraseña | Omisión del paso, códigos reutilizables |

Buenas prácticas: cookies con `HttpOnly`, `Secure` y `SameSite`; sesiones que **caducan** y se renuevan al iniciar sesión; límite de intentos; y MFA en lo sensible. La UD04 ya trató el almacenamiento de las contraseñas.

## 3. Inventario del servicio web

Antes de atacar, se mapea qué hay detrás:

| Qué | Herramienta |
|---|---|
| Servidor, lenguaje, framework, versiones | `whatweb`, cabeceras HTTP, Wappalyzer |
| Rutas y ficheros ocultos | `ffuf`, `gobuster` con diccionarios |
| Endpoints de la API | Documentación, tráfico del propio uso |
| Certificado y configuración TLS | `testssl.sh`, SSL Labs |
| Cabeceras de seguridad | CSP, HSTS, `X-Content-Type-Options` |

## 4. El proxy de interceptación

Un **proxy de interceptación** se pone entre el navegador y el servidor y deja ver y **modificar** cada petición antes de enviarla. Es la herramienta central de la auditoría web.

| Herramienta | Notas |
|---|---|
| **OWASP ZAP** | Libre y completo: proxy, araña, escáner pasivo y activo, fuzzer |
| **Burp Suite Community** | El estándar del sector; la edición gratuita permite interceptar y repetir |

Flujo: configuras el navegador para pasar por el proxy (FoxyProxy), instalas su certificado para ver HTTPS, navegas la aplicación con uso normal (el proxy va construyendo el mapa), y después repites y modificas peticiones concretas para probar.

> [!TIP]
> **Mira una petición normal antes de cambiar nada.** Cuando sabes cómo es lo correcto, lo raro salta a la vista.

## 5. OWASP Top 10 (edición 2025)

La [lista 2025](https://owasp.org/Top10/) ordena los riesgos más críticos de las aplicaciones web:

| # | Riesgo | En una palabra |
|---|---|---|
| A01 | Pérdida de control de acceso | Hacer lo que no te toca |
| A02 | Fallos criptográficos | Datos mal protegidos o en claro |
| A03 | Inyección | SQL, comandos, LDAP (incluye XSS) |
| A04 | Diseño inseguro | Faltó pensar la seguridad desde el principio |
| A05 | Configuración de seguridad incorrecta | Valores por defecto, errores verbosos |
| A06 | Componentes vulnerables y desactualizados | Librerías con CVE |
| A07 | Fallos de identificación y autenticación | Sesiones y contraseñas mal gestionadas |
| A08 | Fallos de integridad del software y los datos | Actualizaciones y dependencias sin verificar |
| A09 | Fallos de registro y monitorización | No te enteras de que te atacan |
| A10 | Fallos del lado del servidor (SSRF y otros) | El servidor pide recursos por ti |

> [!NOTE]
> La estructura del Top 10 2025 reordena y combina categorías respecto a la de 2021 (por ejemplo, agrupa riesgos de la cadena de suministro). Lo importante no es memorizar el número, sino reconocer el fallo y saber corregirlo. Comprueba siempre la edición vigente en [owasp.org/Top10](https://owasp.org/Top10/).

### Tres fallos que verás seguro

**Inyección SQL (A03).** Si la aplicación construye la consulta pegando texto del usuario:

```sql
SELECT * FROM usuarios WHERE user = 'ana' AND pass = '  lo que escriba el usuario  ';
```

Escribiendo `' OR '1'='1` la condición siempre es cierta. La corrección es usar **consultas parametrizadas** (la base de datos recibe el dato como dato, nunca como parte de la orden) y validar la entrada. `sqlmap` automatiza la detección y la explotación.

**Cross-Site Scripting, XSS (A03).** La aplicación devuelve en la página texto del usuario sin escapar, y el navegador lo ejecuta como código. Permite robar cookies de sesión o actuar en nombre de la víctima. Corrección: **escapar la salida** según el contexto y una **Content-Security-Policy**.

**Pérdida de control de acceso (A01).** Cambiar `?id=42` por `?id=43` y ver el pedido de otro cliente (referencia directa a objetos insegura, IDOR). Corrección: comprobar en el **servidor**, en cada petición, que el usuario tiene permiso sobre ese recurso.

{{< ilustra id="ud06-pdo" alt="Si el texto del usuario se pega dentro de la consulta, puede cambiarla y devolver todas las filas. Con una consulta preparada, el texto viaja aparte y se trata siempre como un dato." pie="Con prepare y execute, lo que escribe el usuario nunca se convierte en parte de la orden." >}}

## 6. Pruebas manuales frente a herramientas

| Enfoque | Encuentra bien | Se le escapa |
|---|---|---|
| **Manual** | Lógica de negocio, control de acceso, cadenas de pasos | Es más lento |
| **Escáner automático** | Inyecciones, configuraciones, componentes con CVE | La lógica; genera falsos positivos |

Lo profesional es **combinar**: el escáner cubre lo repetitivo y el auditor dedica el tiempo a lo que una máquina no entiende, como que un usuario normal pueda llegar al panel de administración.

### Herramientas de explotación web

| Herramienta | Para |
|---|---|
| **sqlmap** | Detectar y explotar inyección SQL |
| **OWASP ZAP** (escáner activo) | Barrido general de vulnerabilidades |
| **Nikto** | Configuraciones y ficheros peligrosos conocidos |
| **ffuf / gobuster** | Descubrir rutas y parámetros |
| **wpscan** | Auditar WordPress |

## 7. Automatizar conexiones: Selenium

El RD cita la **automatización de conexiones a servidores web** (ejemplo: Selenium). **Selenium** controla un navegador real desde un script (Python), lo que sirve para:

- Rellenar formularios de varios pasos que un escáner no sabe seguir.
- Mantener una sesión autenticada mientras otra herramienta prueba.
- Reproducir un error una y otra vez para confirmarlo.

Es también la base de las pruebas automáticas de los desarrolladores, así que conecta con [Integración continua](https://lorenalresusta.github.io/Integracion-Continua/) y con la puesta en producción segura.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud05-web/ud05-juego/): quiz, parejas y caza de errores.

## Para saber más

{{< recurso tipo="Docs" titulo="OWASP Web Security Testing Guide" autor="OWASP" url="https://owasp.org/www-project-web-security-testing-guide/" desc="La metodología de referencia para auditar aplicaciones web, prueba a prueba." >}}
{{< recurso tipo="Docs" titulo="OWASP Top 10" autor="OWASP" url="https://owasp.org/Top10/" desc="Los diez riesgos más críticos, con ejemplos y prevención. Comprueba la edición vigente." >}}
{{< recurso tipo="Curso" titulo="OWASP Juice Shop · Pwning Guide" autor="OWASP" url="https://pwning.owasp-juice.shop/" desc="Guía para resolver los retos de la aplicación vulnerable del laboratorio." >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Cuál es la corrección correcta de una inyección SQL?"
  options: ["Filtrar la palabra SELECT", "Usar consultas parametrizadas, que tratan el dato como dato y no como parte de la orden", "Cifrar la base de datos", "Poner un captcha"]
  answer: 1
  explain: "La consulta parametrizada separa la orden de los datos; el filtrado de palabras se esquiva fácilmente."
- q: "Cambiando `?id=42` por `?id=43` ves el pedido de otro cliente. ¿Qué riesgo del Top 10 es?"
  options: ["Inyección", "Pérdida de control de acceso (IDOR)", "Fallos criptográficos", "SSRF"]
  answer: 1
  explain: "El servidor no comprueba que el recurso pertenece a quien lo pide: es un fallo de control de acceso."
- q: "¿Para qué sirve un proxy de interceptación como ZAP o Burp?"
  options: ["Para acelerar la web", "Para ver y modificar cada petición entre el navegador y el servidor", "Para cifrar el tráfico", "Para escanear puertos"]
  answer: 1
  explain: "Es la herramienta central de la auditoría web: permite manipular las peticiones."
- q: "Una cookie de sesión sin el atributo `HttpOnly`, ¿qué ataque facilita?"
  options: ["Fuerza bruta", "Que un XSS pueda leerla desde JavaScript y robar la sesión", "Inyección SQL", "SSRF"]
  answer: 1
  explain: "`HttpOnly` impide que el JavaScript de la página (y por tanto un XSS) acceda a la cookie."
- q: "¿Por qué no basta con un escáner automático en una auditoría web?"
  options: ["Porque es muy caro", "Porque no entiende la lógica de negocio ni el control de acceso y genera falsos positivos", "Porque es ilegal", "Porque solo funciona en WordPress"]
  answer: 1
  explain: "Las herramientas cubren lo repetitivo; los fallos de lógica requieren criterio humano."
{{< /quiz >}}
