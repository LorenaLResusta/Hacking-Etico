---
title: "UD04 · Teoría"
weight: 1
bookToc: true
---

# UD04 · Post-explotación y persistencia

## Resumen del tema

Un acceso aislado vale poco; lo peligroso es lo que viene después. El atacante **administra** el equipo comprometido, **rompe contraseñas** para moverse con cuentas legítimas, **pivota** hacia redes que no eran accesibles y deja **persistencia** para no depender del fallo inicial. El auditor reproduce estos pasos para medir hasta dónde llegaría y, sobre todo, para mostrar cómo se detecta y se limpia.

{{< ra "RA4:a,b,c,d" >}}

### Objetivos de aprendizaje

- Administrar sistemas de forma remota desde la línea de comandos, por las buenas y entendiendo el abuso.
- Explicar cómo se almacenan las contraseñas y auditarlas con diccionario, fuerza bruta y tablas rainbow.
- Reproducir un pivotaje hacia un segmento interno y proponer cómo cortarlo.
- Reconocer técnicas de persistencia, detectarlas y eliminarlas.

---

## 1. Administración remota desde la línea de comandos

| Herramienta | Sistema | Uso legítimo |
|---|---|---|
| **SSH** | Linux, Windows | Administración segura; túneles |
| **PowerShell Remoting / WinRM** | Windows | Administración de parques Windows |
| **psexec, WMI** | Windows | Ejecución remota (también abusadas por atacantes) |

Las mismas herramientas que usa un administrador son las que abusa un atacante: la diferencia la marcan **quién** las usa, **desde dónde** y **cuándo**. De ahí que el defensor vigile inicios de sesión remotos a horas raras, desde IP nuevas o con cuentas de servicio.

## 2. Cómo se guardan las contraseñas

Una aplicación bien hecha **no guarda** la contraseña, sino su **hash**: un resumen de un solo sentido. Al iniciar sesión, calcula el hash de lo que escribes y lo compara.

| Concepto | Qué es | Por qué importa |
|---|---|---|
| **Hash** | Resumen irreversible (SHA-256, bcrypt…) | No se puede «deshacer», pero sí probar candidatos |
| **Sal (*salt*)** | Valor aleatorio distinto por usuario, se añade antes de aplicar el hash | Dos personas con la misma contraseña tienen hash distinto; inutiliza las tablas rainbow |
| **Función lenta** | bcrypt, scrypt, **Argon2** | Hacen cada intento costoso: frenan la fuerza bruta |
| **Pimienta (*pepper*)** | Secreto global fuera de la base de datos | Capa extra si roban solo la base de datos |

> [!IMPORTANT]
> Un SHA-256 «pelado» es malísimo para contraseñas: una GPU prueba miles de millones por segundo. [OWASP recomienda **Argon2id**](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) (o bcrypt donde no haya Argon2), siempre con sal. El atacante solo puede auditar contraseñas si ha robado antes los hashes; el objetivo del auditor es demostrar lo fácil (o difícil) que sería.

{{< ilustra id="hash-sal" alt="Ana y Luis usan la misma contraseña, sol123. A cada uno se le añade una sal distinta antes de calcular el hash, y en la base de datos quedan dos hashes diferentes." pie="La contraseña es la misma, pero quien robe la tabla no puede saberlo." >}}

## 3. Ataques contra contraseñas

| Ataque | Cómo funciona | Contramedida |
|---|---|---|
| **Diccionario** | Prueba listas de contraseñas frecuentes (rockyou) | Rechazar contraseñas filtradas; longitud mínima |
| **Fuerza bruta** | Prueba todas las combinaciones | Funciones lentas; frases de paso largas |
| **Híbrido** | Diccionario con variaciones (`Verano2025!`) | No permitir patrones predecibles |
| **Tablas rainbow** | Tablas precalculadas hash→texto | **Sal** única por usuario |
| **Credential stuffing** | Prueba credenciales filtradas de otros sitios | No reutilizar; segundo factor |
| **Password spraying** | Una contraseña común contra muchas cuentas | Bloqueo por cuenta e IP; detección |

Contra un **formulario web** la velocidad la limita la red y el servidor (decenas por segundo), y hay bloqueos. Contra un **hash robado** la velocidad depende del algoritmo: miles de millones por segundo con MD5, pero muy pocas con Argon2. Esa diferencia es la mejor lección de la unidad.

{{< ilustra id="ud04-contrasenas" alt="Combinaciones posibles. Ocho letras minúsculas: unos 200 mil millones. Ocho caracteres de todo tipo: casi 7 mil billones. Cuatro palabras al azar de una lista de 7776: 3 mil 600 billones. Seis palabras: un 2 seguido de 23 ceros." pie="Cada palabra de más multiplica por miles: alargar compensa más que complicar. La barra es una escala logarítmica." >}}

### Herramientas

- **John the Ripper**: versátil, detecta muchos formatos; `--wordlist`, reglas, modo incremental.
- **hashcat**: usa la GPU, el más rápido para fuerza bruta.
- **Hydra**: prueba credenciales **en vivo** contra servicios (SSH, HTTP, FTP). En el laboratorio y con límites.

> [!TIP]
> **Prueba con tu propia clave.** Crea en el laboratorio un usuario con una contraseña corta y otro con cuatro palabras. Compara cuánto tarda cada una en caer.

## 4. Pivotaje

Tras comprometer una máquina de la zona expuesta, el atacante la usa como **trampolín** para llegar a redes internas que no veía desde fuera.

```mermaid
flowchart LR
    K[kali<br/>atacante] --> P[puente<br/>comprometida<br/>2 tarjetas]
    P -. túnel .-> M[meta · 10.10.20.11]
    P -. túnel .-> S[soc · 10.10.20.30]
```

Técnicas: reenvío de puertos y túneles con SSH (`-L`, `-R`, `-D` con proxy SOCKS), o el módulo de rutas de Meterpreter. La **defensa** es la **segmentación**: cortafuegos entre zonas, reglas que solo permitan lo necesario y detección de tráfico lateral inesperado (una máquina de la DMZ no debería iniciar conexiones a la intranet).

## 5. Persistencia (puertas traseras)

Para no depender del fallo inicial, el atacante deja formas de volver:

| Técnica | Linux | Windows |
|---|---|---|
| Cuenta nueva o clave SSH añadida | `~/.ssh/authorized_keys` | Usuario local, RID hijacking |
| Tarea programada | `cron`, `systemd timer` | Tareas programadas, claves `Run` |
| Servicio o demonio | unit de systemd | servicio Windows |
| **RAT** (troyano de acceso remoto) | binario que llama «a casa» | ídem |
| Web shell | script en el servidor web | ídem |

### Detección y limpieza

| Señal | Herramienta |
|---|---|
| Ficheros del sistema modificados | **Wazuh FIM**, AIDE, Tripwire |
| Rootkits conocidos | `chkrootkit`, `rkhunter` |
| Tareas y servicios nuevos | Auditd, Sysmon, revisión de `cron` y systemd |
| Conexiones salientes raras | Suricata, netflow, EDR |
| Claves SSH y cuentas que no tocan | Revisión periódica, gestión de identidades |

> [!CAUTION]
> En un pentest la persistencia se **demuestra y se retira**: se documenta que sería posible, se deja la mínima prueba acordada y se elimina antes de cerrar. Dejar una puerta trasera «olvidada» es, además de poco profesional, un riesgo que el cliente no aceptó.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud04-postexplotacion/ud04-juego/): quiz, parejas y caza de errores.

## Para saber más

{{< recurso tipo="Docs" titulo="OWASP · Password Storage Cheat Sheet" autor="OWASP" url="https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html" desc="Cómo deben guardarse las contraseñas: Argon2id, bcrypt, sal y parámetros." >}}
{{< recurso tipo="Docs" titulo="hashcat wiki" autor="hashcat" url="https://hashcat.net/wiki/" desc="Modos de ataque, formatos de hash y ejemplos." >}}
{{< recurso tipo="Docs" titulo="GTFOBins" autor="GTFOBins" url="https://gtfobins.github.io/" desc="Binarios de Unix que pueden usarse para escalar o persistir, y cómo evitarlo." >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Para qué sirve la sal (*salt*) en el almacenamiento de contraseñas?"
  options: ["Para cifrar el disco", "Para que dos contraseñas iguales tengan hash distinto y las tablas rainbow no sirvan", "Para acelerar el inicio de sesión", "Para recuperar la contraseña original"]
  answer: 1
  explain: "La sal es única por usuario; obliga a atacar cada hash por separado y anula las tablas precalculadas."
- q: "Has robado una base de datos con hashes. ¿Cuándo tardarás más en romperlos?"
  options: ["Si están en MD5", "Si están en SHA-1", "Si están en Argon2id con buena configuración", "Da igual el algoritmo"]
  answer: 2
  explain: "Las funciones lentas como Argon2 hacen cada intento costoso: la fuerza bruta se vuelve inviable."
- q: "¿Qué es el pivotaje?"
  options: ["Cambiar de contraseña", "Usar una máquina comprometida para alcanzar redes internas que no eran accesibles desde fuera", "Reiniciar un servicio", "Cifrar el tráfico"]
  answer: 1
  explain: "La máquina comprometida actúa de trampolín; la segmentación es la principal defensa."
- q: "En un pentest, ¿qué se hace con una puerta trasera que has instalado para demostrar persistencia?"
  options: ["Se deja por si el cliente quiere volver a probar", "Se documenta y se retira antes de cerrar la auditoría", "Se vende", "Se deja oculta"]
  answer: 1
  explain: "El auditor demuestra que sería posible y limpia; dejarla sería un riesgo no autorizado."
- q: "¿Qué herramienta ayuda a detectar que un fichero del sistema ha sido modificado por una puerta trasera?"
  options: ["Nmap", "Un sistema de integridad de ficheros como Wazuh FIM o AIDE", "hashcat", "Wireshark"]
  answer: 1
  explain: "El control de integridad de ficheros avisa cuando cambia algo que no debería cambiar."
{{< /quiz >}}
