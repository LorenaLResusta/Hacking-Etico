---
title: "UD05 · Prácticas"
weight: 2
bookToc: true
---

# UD05 · Prácticas

{{< ra "RA5:a,b,c,d,e,f" >}}

> [!CAUTION]
> Todas las prácticas se hacen contra las aplicaciones vulnerables del laboratorio (Juice Shop, DVWA, WebGoat en `web`), que existen para ser atacadas. Nunca contra una web real sin autorización.

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [5.1 El proxy y el mapa de la aplicación](#práctica-51--el-proxy-y-el-mapa-de-la-aplicación) | Guiada | ●○○ | 2,5 | RA5: a, c |
| [5.2 Autenticación y sesiones](#práctica-52--autenticación-y-sesiones) | Guiada | ●●○ | 3 | RA5: a, b |
| [5.3 Inyección SQL](#práctica-53--inyección-sql) | Guiada | ●●○ | 3,5 | RA5: c, d, f |
| [5.4 Cross-Site Scripting y control de acceso](#práctica-54--cross-site-scripting-y-control-de-acceso) | Autónoma | ●●○ | 3 | RA5: d |
| [5.5 Automatizar con Selenium](#práctica-55--automatizar-con-selenium) | Guiada | ●●○ | 2,5 | RA5: c |
| [5.6 Escáneres web](#práctica-56--escáneres-web) | Guiada | ●●○ | 2 | RA5: e, f |
| [5.7 Hallazgos web de MiTienda](#práctica-57--hallazgos-web-de-mitienda) | Proyecto | ●●○ | 1,5 | RA5: f |
| **Total** | | | **18 h** | |

---

## Práctica 5.1 · El proxy y el mapa de la aplicación

{{< practica num="5.1" tipo="Guiada" duracion="2,5 h" nivel="1" ra="RA5: a, c" entorno="kali · navegador + FoxyProxy · OWASP ZAP" entrega="web/mapa.md" >}}

#### Objetivo

Configurar el proxy, entender el flujo de peticiones de una aplicación y localizar dónde entran datos del usuario.

#### Desarrollo

1. Arranca ZAP en `kali`, configura FoxyProxy en el navegador e instala el certificado de ZAP para ver HTTPS.
2. Navega Juice Shop (`http://192.168.56.43:3000`) con uso normal: regístrate, mira productos, haz un pedido de prueba. Observa cómo ZAP construye el árbol del sitio.
3. Identifica y anota: cómo se envía el inicio de sesión, qué cookie de sesión se emite y con qué atributos (`HttpOnly`, `Secure`, `SameSite`), y tres puntos donde entran datos del usuario.
4. Coge una petición de inicio de sesión, mándala al **Repetidor** y reenvíala modificada para ver cómo responde.

#### Comprobación

- [ ] Ves el tráfico HTTPS descifrado en ZAP.
- [ ] Documentas los atributos de la cookie de sesión.

---

## Práctica 5.2 · Autenticación y sesiones

{{< practica num="5.2" tipo="Guiada" duracion="3 h" nivel="2" ra="RA5: a, b" entorno="kali · DVWA, Juice Shop · ZAP · whatweb" entrega="web/auth.md" >}}

#### Objetivo

Inventariar el servicio y encontrar debilidades en la autenticación.

#### Desarrollo

1. **Inventario:** con `whatweb` y las cabeceras, anota servidor, tecnologías y versiones de `web`. Comprueba las cabeceras de seguridad (CSP, HSTS) y el nivel TLS con `testssl.sh`.
2. En DVWA (nivel bajo), prueba un ataque de diccionario **al formulario** de login con Hydra, limitando la velocidad. Observa que no hay bloqueo.
3. Sube DVWA a nivel medio/alto y comprueba qué cambia (token anti-CSRF, bloqueos).
4. En Juice Shop, examina cómo se mantiene la sesión (¿cookie?, ¿JWT?). Si es JWT, inspecciónalo en un visor local de JWT sin enviarlo a terceros (hazlo con una librería local) y comprueba si la firma se valida bien.

#### Defensa

Propón para MiTienda: límite de intentos, bloqueo progresivo, cookies seguras, caducidad de sesión y MFA. Relaciónalo con A07 del Top 10.

#### Comprobación

- [ ] El inventario incluye versiones y cabeceras de seguridad ausentes.
- [ ] Explicas por qué el formulario sin bloqueo es vulnerable.

---

## Práctica 5.3 · Inyección SQL

{{< practica num="5.3" tipo="Guiada" duracion="3,5 h" nivel="2" ra="RA5: c, d, f" entorno="kali · DVWA, Juice Shop · sqlmap" entrega="web/H-sqli.md" >}}

#### Objetivo

Encontrar y explotar una inyección SQL a mano y con herramienta, y corregirla.

#### Desarrollo

1. En DVWA (SQL Injection), prueba a mano: `'`, `' OR '1'='1`, y una consulta UNION para extraer nombres de usuario y hashes. Anota cada paso.
2. Captura la petición vulnerable con ZAP y pásala a **sqlmap**:

    ```bash
    sqlmap -r peticion.txt --batch --dbs
    ```

    Enumera bases de datos y, con permiso del profesorado, una tabla. **No** extraigas más de lo necesario para demostrarlo.
3. En Juice Shop, consigue iniciar sesión como administrador mediante inyección en el login (reto clásico de la aplicación).

#### Defensa

Reescribe el fragmento vulnerable con **consulta parametrizada** (en el lenguaje que uses en DAM/DAW) y explica por qué cierra el fallo. Añade validación de entrada y mínimo privilegio en la cuenta de base de datos.

#### Comprobación

- [ ] Demuestras la inyección a mano y con sqlmap.
- [ ] La corrección usa parámetros, no filtrado de palabras.
- [ ] Clasificas el hallazgo como A03 y le das CVSS.

---

## Práctica 5.4 · Cross-Site Scripting y control de acceso

{{< practica num="5.4" tipo="Autónoma" duracion="3 h" nivel="2" ra="RA5: d" entorno="kali · DVWA, Juice Shop" entrega="web/H-xss-acceso.md" >}}

#### Objetivo

Reproducir un XSS y un fallo de control de acceso (IDOR) y proponer su corrección.

#### Enunciado

1. **XSS:** en DVWA (XSS reflejado y almacenado), inyecta un script inofensivo (`alert`) y después uno que **muestre** la cookie (sin enviarla a ningún sitio) para demostrar que un atacante podría robarla.
2. **Control de acceso:** en Juice Shop, accede a un recurso de otro usuario cambiando un identificador (una cesta, un pedido). Documenta la petición.
3. Clasifica cada hallazgo (A03 el XSS, A01 el control de acceso), con evidencia y CVSS.

#### Defensa

Para el XSS: escapado de salida según contexto y una CSP de ejemplo. Para el control de acceso: comprobación de autorización en el servidor en cada petición.

#### Comprobación

- [ ] El XSS se demuestra sin enviar la cookie a terceros.
- [ ] La corrección del IDOR se hace en el servidor, no ocultando el identificador.

---

## Práctica 5.5 · Automatizar con Selenium

{{< practica num="5.5" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA5: c" entorno="kali · Python 3 · Selenium · Juice Shop" entrega="web/selenium/*.py + notas.md" >}}

#### Objetivo

Automatizar la interacción con una aplicación web para reproducir un flujo y confirmar un fallo.

#### Desarrollo

1. Instala Selenium y un driver de navegador en `kali`.
2. Escribe un script que: abra Juice Shop, inicie sesión con una cuenta de prueba y recorra un flujo de varios pasos (buscar un producto, añadirlo a la cesta).
3. Amplía el script para **reproducir** uno de los fallos de 5.3 o 5.4 de forma repetible (enviar la entrada maliciosa y comprobar la respuesta).
4. Explica cómo este mismo enfoque sirve a quien **desarrolla** para probar que un fallo ya no vuelve (prueba de regresión), enlazándolo con integración continua.

#### Comprobación

- [ ] El script completa el flujo sin intervención.
- [ ] Reproduce el fallo de forma consistente.

---

## Práctica 5.6 · Escáneres web

{{< practica num="5.6" tipo="Guiada" duracion="2 h" nivel="2" ra="RA5: e, f" entorno="kali · OWASP ZAP (escáner activo), Nikto · Juice Shop, web" entrega="web/escaner.md" >}}

#### Objetivo

Usar escáneres automáticos, interpretar sus informes y separar hallazgos reales de ruido.

#### Desarrollo

1. Lanza el **escáner activo** de ZAP contra Juice Shop (con la araña primero para que conozca el sitio).
2. Lanza **Nikto** contra `web`: `nikto -h http://192.168.56.43:8080`.
3. Del informe de ZAP, elige cinco alertas: confirma a mano cuáles son reales y cuáles falsos positivos.
4. Compara lo que encontró el escáner con lo que encontraste tú a mano en 5.3 y 5.4. ¿Qué vio cada uno?

#### Defensa

Argumenta, con tu propio resultado, por qué una auditoría combina herramienta y trabajo manual.

#### Comprobación

- [ ] Al menos un hallazgo del escáner se descarta como falso positivo con motivo.
- [ ] Señalas un fallo que el escáner no vio y tú sí (o al revés).

---

## Práctica 5.7 · Hallazgos web de MiTienda

{{< practica num="5.7" tipo="Proyecto" duracion="1,5 h" nivel="2" ra="RA5: f" entorno="Markdown · resultados de 5.1-5.6" entrega="hallazgos/web/*.md" >}}

#### Enunciado

Reunid los hallazgos web en el informe, cada uno mapeado a su categoría del **OWASP Top 10** y a su **CWE**, con evidencia, CVSS y corrección. Añadid una tabla que relacione cada hallazgo con la práctica donde se encontró.

#### Comprobación

- [ ] Cada hallazgo tiene categoría OWASP, CWE y corrección.
- [ ] No hay datos reales en las evidencias.
