---
title: "UD06 · Prácticas"
weight: 2
bookToc: true
---

# UD06 · Prácticas

{{< ra "RA2:a,b,c,d,e,f,g" >}}

> [!CAUTION]
> Todas las prácticas de Wi-Fi se hacen **solo** con el punto de acceso del aula, preparado por el profesorado y aislado de la red del centro. Capturar o atacar cualquier otra red, aunque aparezca en la lista, es una interceptación de comunicaciones (art. 197 bis del Código Penal). No se captura tráfico de dispositivos que no sean del laboratorio.

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [6.1 Modo monitor y rastreo](#práctica-61--modo-monitor-y-rastreo) | Guiada | ●○○ | 1,5 | RA2: a |
| [6.2 Los cifrados, comparados](#práctica-62--los-cifrados-comparados) | Guiada | ●○○ | 2 | RA2: b |
| [6.3 Capturar y auditar el saludo (AP del aula)](#práctica-63--capturar-y-auditar-el-saludo-ap-del-aula) | Guiada | ●●○ | 3 | RA2: c, d |
| [6.4 Otros sistemas inalámbricos](#práctica-64--otros-sistemas-inalámbricos) | Autónoma | ●●○ | 2 | RA2: e |
| [6.5 Equipo rojo contra equipo azul](#práctica-65--equipo-rojo-contra-equipo-azul) | Reto | ●●● | 2 | RA2: f |
| [6.6 El informe final de la auditoría](#práctica-66--el-informe-final-de-la-auditoría) | Proyecto | ●●● | 2,5 | RA2: g |
| **Total** | | | **13 h** | |

---

## Práctica 6.1 · Modo monitor y rastreo

{{< practica num="6.1" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA2: a" entorno="kali · adaptador con modo monitor · aircrack-ng" entrega="wifi/rastreo.md" >}}

#### Objetivo

Configurar la tarjeta en modo monitor y detectar las redes y los clientes del entorno del aula.

#### Desarrollo

1. Identifica el adaptador (`iw dev`) y comprueba que soporta modo monitor.
2. Activa el modo monitor: `sudo airmon-ng start wlan0` (y detén los procesos que interfieran).
3. Rastrea con `sudo airodump-ng wlan0mon`. Identifica el **punto de acceso del aula** por su BSSID y canal (el profesorado los indica).
4. Fija la captura a ese BSSID y canal. Anota los clientes conectados.
5. Vuelve al modo gestionado al terminar.

#### Comprobación

- [ ] El adaptador queda en modo monitor y vuelve a gestionado.
- [ ] Trabajas solo con el BSSID del aula.

---

## Práctica 6.2 · Los cifrados, comparados

{{< practica num="6.2" tipo="Guiada" duracion="2 h" nivel="1" ra="RA2: b" entorno="AP del aula configurable · kali" entrega="wifi/cifrados.md" >}}

#### Objetivo

Comparar en la práctica los cifrados Wi-Fi y entender por qué unos están rotos.

#### Desarrollo

1. El profesorado configura el punto de acceso del aula sucesivamente como **abierto**, **WEP**, **WPA2-PSK** y, si el equipo lo permite, **WPA3-SAE**.
2. En cada caso, captura un poco de tráfico en modo monitor y observa qué puedes ver: en abierto, el contenido; en los cifrados, solo metadatos (BSSID, clientes, tamaño de tramas).
3. Para WEP (solo con fines didácticos, en el AP del aula), captura tráfico con muchos vectores de inicialización y comprueba lo rápido que `aircrack-ng` recupera la clave.
4. Rellena una tabla: cifrado, qué se ve, cómo se audita, tiempo orientativo.

#### Defensa

Recomienda a MiTienda el cifrado y la configuración (PMF, WPS, red de invitados) y justifícalo.

#### Comprobación

- [ ] Explicas la diferencia entre lo que se ve en abierto y en cifrado.
- [ ] Argumentas por qué WEP no se usa nunca.

---

## Práctica 6.3 · Capturar y auditar el saludo (AP del aula)

{{< practica num="6.3" tipo="Guiada" duracion="3 h" nivel="2" ra="RA2: c, d" entorno="AP del aula (WPA2 con clave conocida) · aircrack-ng, hashcat" entrega="wifi/H-wpa.md" >}}

#### Objetivo

Capturar el saludo de 4 vías del punto de acceso del aula y auditar su contraseña fuera de línea.

#### Desarrollo

El profesorado pone en el AP del aula una contraseña WPA2 **conocida y de práctica** (por ejemplo, una palabra del diccionario rockyou), y más tarde una frase de paso larga.

1. En modo monitor, captura fijando BSSID y canal: `sudo airodump-ng --bssid <BSSID> -c <canal> -w wifi/captura wlan0mon`.
2. Fuerza una reconexión de un **cliente de prueba del laboratorio** con una desautenticación dirigida para capturar el saludo (`aireplay-ng --deauth`). Hazlo solo sobre el cliente de práctica.
3. Confirma que capturaste el saludo (`WPA handshake` en airodump).
4. Audita la captura con un diccionario: `aircrack-ng -w rockyou.txt wifi/captura*.cap` (o conviértela y usa hashcat).
5. Repite con la **frase de paso larga**: comprueba que el diccionario ya no la encuentra.

#### Defensa

Con el resultado, fija la política de Wi-Fi de MiTienda: longitud mínima de la clave, WPA3 donde se pueda, PMF para dificultar la desautenticación, y red de invitados separada.

#### Comprobación

- [ ] Capturaste el saludo y auditaste la clave débil.
- [ ] La frase de paso larga resiste el diccionario.
- [ ] La desautenticación se limitó al cliente de práctica.

---

## Práctica 6.4 · Otros sistemas inalámbricos

{{< practica num="6.4" tipo="Autónoma" duracion="2 h" nivel="2" ra="RA2: e" entorno="kali · bluetoothctl · lector NFC (opcional)" entrega="wifi/otros.md" >}}

#### Objetivo

Caracterizar otros sistemas de comunicación inalámbrica y sus riesgos, con los dispositivos del laboratorio.

#### Enunciado

1. **Bluetooth:** con `bluetoothctl` descubre los dispositivos **del laboratorio** (una baliza o un periférico de prueba). Anota su dirección, nombre y servicios. Investiga un riesgo conocido del emparejamiento.
2. **RFID/NFC** (si hay lector): lee una tarjeta de prueba del laboratorio y describe qué datos entrega y qué significaría clonarla.
3. Para dos sistemas más de la tabla de la teoría (Zigbee, LoRaWAN, redes móviles), resume en qué se usan y su riesgo principal, con una fuente.

#### Comprobación

- [ ] Solo se han explorado dispositivos del laboratorio.
- [ ] Cada sistema tiene su uso, su riesgo y una fuente.

---

## Práctica 6.5 · Equipo rojo contra equipo azul

{{< practica num="6.5" tipo="Reto" duracion="2 h" nivel="3" ra="RA2: f" entorno="laboratorio completo · soc con Wazuh" entrega="rojo-azul/informe.md" >}}

#### Objetivo

Enfrentar ataque y defensa sobre todo lo aprendido y medir la capacidad de detección.

#### Enunciado

La clase se divide en **rojo** y **azul** (el profesorado hace de morado).

- **Rojo:** con un alcance acotado, intenta llegar desde `kali` hasta un «objetivo» marcado en la intranet, usando técnicas de las UD02 a UD06. Registra cada acción con su hora.
- **Azul:** con Wazuh y Suricata en `soc`, detecta, documenta y contiene. Registra qué alerta vio y cuándo.
- Al final se **cruzan los registros**: qué acciones del rojo detectó el azul, cuáles no y por qué.

#### Comprobación

- [ ] El rojo respetó el alcance y dejó traza de sus acciones.
- [ ] El azul tiene una línea de tiempo de detecciones.
- [ ] Se identifican al menos dos puntos ciegos de la defensa.

---

## Práctica 6.6 · El informe final de la auditoría

{{< practica num="6.6" tipo="Proyecto" duracion="2,5 h" nivel="3" ra="RA2: g" entorno="Markdown · todos los hallazgos del curso" entrega="informe-final.md + presentación" >}}

#### Objetivo

Montar el informe completo de la auditoría de MiTienda y presentarlo a la «dirección».

#### Enunciado

1. Reunid todos los hallazgos (UD02 a UD06) en el [informe](/guia/proyecto/) con su plantilla.
2. Escribid el **resumen ejecutivo** (una página, sin jerga): riesgo general, los tres hallazgos más graves para el negocio, qué corregir primero y su coste orientativo.
3. Montad el **plan de corrección** priorizado por riesgo, con responsable y plazo, y una propuesta de **retest**.
4. Preparad una presentación de **15 minutos** para la clase, que hace de dirección de MiTienda.

#### Comprobación

- [ ] El resumen ejecutivo lo entiende alguien sin conocimientos técnicos.
- [ ] Cada hallazgo tiene evidencia, riesgo, corrección y detección.
- [ ] El plan está ordenado por riesgo, no por unidad.
- [ ] Ningún dato real aparece en el informe.
