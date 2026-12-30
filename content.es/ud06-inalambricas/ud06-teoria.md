---
title: "UD06 · Teoría"
weight: 1
bookToc: true
---

# UD06 · Redes inalámbricas, equipo rojo y azul

## Resumen del tema

Las ondas no se detienen en la pared: cualquiera con una antena puede **escuchar** una red Wi-Fi, aunque no pueda leer lo que va cifrado. Auditar el Wi-Fi es comprobar qué cifrado usa, si la contraseña aguanta y si hay puntos de acceso que no deberían estar. El curso termina enfrentando a un **equipo rojo** (ataca) y un **equipo azul** (defiende) sobre todo lo aprendido, y con el informe final.

{{< ra "RA2:a,b,c,d,e,f,g" >}}

### Objetivos de aprendizaje

- Configurar los modos de la tarjeta de red inalámbrica.
- Describir los cifrados Wi-Fi y sus puntos débiles.
- Detectar redes y capturar tráfico como paso previo a la auditoría.
- Auditar la red del aula y otros sistemas inalámbricos.
- Trabajar con la dinámica de equipo rojo y azul y redactar el informe.

---

## 1. Modos de la tarjeta de red inalámbrica

| Modo | Qué hace | Para qué |
|---|---|---|
| **Gestionado** (*managed*) | Cliente normal de un punto de acceso | Uso cotidiano |
| **Maestro** (*master/AP*) | La tarjeta **es** el punto de acceso | Montar una red |
| **Ad-hoc** | Equipos entre sí sin punto de acceso | Redes sin infraestructura |
| **Monitor** | Escucha **todo** el tráfico del canal, sin asociarse | Auditoría: capturar lo que hay en el aire |

El modo monitor (y la **inyección** de paquetes) necesita un adaptador con un **chipset compatible** y los drivers adecuados; no todas las tarjetas valen. En Linux se activa con `airmon-ng` o con `iw`.

{{< ilustra id="ud06-monitor" alt="En modo gestionado, la tarjeta solo atiende lo que va para ella. En modo monitor, escucha todo lo que hay en el aire en ese canal, aunque no sea suyo." pie="En modo monitor la tarjeta no filtra: lo oye todo." >}}

## 2. Cifrados Wi-Fi

| Cifrado | Año | Estado | Punto débil |
|---|---|---|---|
| **Abierta** | — | Inseguro | Todo el tráfico en claro |
| **WEP** | 1999 | **Roto** | El vector de inicialización se repite; se rompe en minutos capturando tráfico |
| **WPA (TKIP)** | 2003 | Obsoleto | Parche sobre WEP; vulnerable |
| **WPA2 (AES-CCMP)** | 2004 | Aceptable con buena clave | El saludo de 4 vías se captura y la **contraseña** se audita fuera de línea; KRACK (2017) |
| **WPA3 (SAE)** | 2018 | Actual | SAE («Dragonfly») resiste el ataque de diccionario fuera de línea; ataques Dragonblood en implementaciones antiguas |

> [!IMPORTANT]
> Contra WPA2, el ataque **no rompe el cifrado**: captura el saludo y después prueba contraseñas **fuera de línea**. Por eso una contraseña Wi-Fi larga y aleatoria (una frase de paso) es la mejor defensa. WPA3 corrige justamente esto: ya no se puede probar el diccionario fuera de línea.

### El saludo de 4 vías (WPA2)

Cuando un dispositivo se conecta, intercambia cuatro mensajes con el punto de acceso para derivar las claves de sesión. Ese intercambio **no contiene la contraseña**, pero sí permite comprobar candidatos. El auditor captura el saludo (a veces forzando una reconexión con un mensaje de **desautenticación**) y luego lo prueba contra un diccionario.

## 3. Ataques y defensas Wi-Fi

| Ataque | Cómo | Defensa |
|---|---|---|
| **Captura y auditoría de contraseña** | Capturar el saludo, diccionario | Clave larga y aleatoria; WPA3 |
| **Desautenticación** | Expulsar a un cliente para capturar su reconexión | Tramas de gestión protegidas (802.11w / PMF) |
| **Punto de acceso gemelo** (*evil twin*) | Red falsa con el mismo nombre | WPA2/3-Enterprise con certificado; avisar a los usuarios |
| **Portal cautivo falso** | Página que pide la contraseña | Formación; no introducir credenciales en redes abiertas |
| **WPS por PIN** | Fuerza bruta del PIN de 8 dígitos | Desactivar WPS |

Defensa general: WPA3 (o WPA2 con frase de paso fuerte), PMF activado, WPS desactivado, red de **invitados** separada de la corporativa, y 802.1X con certificados en entornos grandes.

## 4. Otros sistemas inalámbricos

El RD pide caracterizar **otros** sistemas de comunicación inalámbrica:

| Sistema | Uso | Riesgo típico |
|---|---|---|
| **Bluetooth / BLE** | Periféricos, balizas, IoT | Emparejamiento inseguro, rastreo, BlueBorne (versiones antiguas) |
| **RFID / NFC** | Tarjetas de acceso, pago | Clonado de tarjetas de baja frecuencia, lectura a distancia |
| **Zigbee / Z-Wave** | Domótica, sensores | Claves por defecto, poco cifrado |
| **LoRaWAN** | Sensores a larga distancia | Gestión de claves |
| **Redes móviles (2G-5G)** | Telefonía y datos | IMSI catchers en 2G; mejor en 4G/5G |

En el laboratorio se exploran con `bluetoothctl`/`hcitool` (Bluetooth) y, si hay material, un lector NFC. **Nunca** sobre dispositivos de terceros.

## 5. Equipo rojo y equipo azul

| Equipo | Papel |
|---|---|
| **Rojo** | Simula al atacante: busca entrar y moverse sin ser visto |
| **Azul** | Defiende: detecta, contiene y responde |
| **Morado** | Coordina a los dos para que el azul aprenda de cada acción del rojo |

Un ejercicio de rojo contra azul mide algo que un pentest normal no mide: la **capacidad de detección y respuesta**. El valor no está en «ganar», sino en lo que el azul aprende sobre sus puntos ciegos. Enlaza directamente con [Incidentes de ciberseguridad](https://lorenalresusta.github.io/Incidentes-Seguridad/).

{{< ilustra id="ud06-rojo-azul" alt="El equipo rojo ataca, el azul defiende y el morado hace que se cuenten lo que han visto para que el azul mejore." pie="El morado no es un tercero en discordia: junta lo que sabe cada uno." >}}

## 6. El informe de auditoría

El entregable que da valor a todo el módulo. Un buen informe tiene:

| Parte | Para quién | Contenido |
|---|---|---|
| **Resumen ejecutivo** | Dirección | Riesgo general, lo más grave, qué hacer primero, coste orientativo. Sin jerga |
| **Alcance y metodología** | Técnicos y dirección | Qué se probó, qué no, cómo y con qué autorización |
| **Hallazgos** | Técnicos | Cada uno con evidencia, riesgo (CVSS), impacto, corrección y detección |
| **Plan de corrección** | Responsables | Priorizado por riesgo, con responsable y plazo |
| **Anexos** | Técnicos | Autorización, salidas de herramientas, registro de actividad |

> [!TIP]
> El resumen ejecutivo se escribe **el último** pero se lee **el primero**. Si quien decide el presupuesto no lo entiende, los hallazgos no se corregirán, por buenos que sean.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud06-inalambricas/ud06-juego/): quiz, parejas y caza de errores.

> [!TIP]
> **Escribe el informe para dos personas.** Una página para quien decide el presupuesto y el detalle para quien lo va a arreglar.

## Para saber más

{{< recurso tipo="Docs" titulo="Aircrack-ng · documentación" autor="Aircrack-ng" url="https://www.aircrack-ng.org/documentation.html" desc="La suite de referencia para auditar Wi-Fi: modo monitor, captura y auditoría." >}}
{{< recurso tipo="Docs" titulo="Wi-Fi Security · WPA3" autor="Wi-Fi Alliance" url="https://www.wi-fi.org/discover-wi-fi/security" desc="Qué aporta WPA3 frente a WPA2 y por qué resiste el ataque de diccionario." >}}
{{< recurso tipo="Docs" titulo="PTES · Reporting" autor="Penetration Testing Execution Standard" url="http://www.pentest-standard.org/index.php/Reporting" desc="Cómo se estructura un informe de pentest profesional." >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué modo de la tarjeta permite capturar todo el tráfico de un canal sin asociarse a la red?"
  options: ["Gestionado", "Maestro", "Monitor", "Ad-hoc"]
  answer: 2
  explain: "El modo monitor escucha el aire sin conectarse a ningún punto de acceso."
- q: "Al auditar WPA2, ¿qué se consigue capturando el saludo de 4 vías?"
  options: ["La contraseña en claro", "Material para probar contraseñas fuera de línea con un diccionario", "El tráfico descifrado al instante", "El PIN de WPS"]
  answer: 1
  explain: "El saludo no contiene la contraseña; permite comprobar candidatos sin estar ya conectado."
- q: "¿Por qué WPA3 es más resistente que WPA2 frente a este ataque?"
  options: ["Usa contraseñas más largas por obligación", "Su intercambio SAE impide probar el diccionario fuera de línea", "Cifra el nombre de la red", "No usa contraseña"]
  answer: 1
  explain: "SAE (Dragonfly) obliga a interactuar con la red en cada intento, así que no sirve capturar y probar después."
- q: "¿Qué defiende contra el ataque de desautenticación?"
  options: ["Desactivar el SSID", "Las tramas de gestión protegidas (802.11w / PMF)", "Cambiar el canal", "Usar WEP"]
  answer: 1
  explain: "PMF protege las tramas de gestión, que son las que el atacante falsifica para expulsar al cliente."
- q: "En un ejercicio de equipo rojo contra azul, ¿qué es lo más valioso?"
  options: ["Que el rojo gane siempre", "Lo que el azul aprende sobre su capacidad de detección y respuesta", "El número de máquinas comprometidas", "Que no haya informe"]
  answer: 1
  explain: "El objetivo es mejorar la detección y la respuesta, no sumar puntos."
{{< /quiz >}}
