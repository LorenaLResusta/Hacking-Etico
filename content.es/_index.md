---
title: "Hacking ético"
weight: 1
bookToc: true
---

# Hacking ético

Apuntes y prácticas del módulo **5025 · Hacking ético**, del curso de especialización de FP de grado superior en **Ciberseguridad en entornos de las tecnologías de la información** ([Real Decreto 479/2020](https://www.boe.es/boe/dias/2020/05/13/pdfs/BOE-A-2020-4963.pdf); currículo de la Comunitat Valenciana en el Decreto 95/2026). Curso **2026/27**.

Una auditoría de seguridad hace lo mismo que un ataque, con tres diferencias que lo cambian todo: hay **permiso por escrito**, hay un **alcance** que no se cruza y al final hay un **informe** para que la organización corrija lo que falla. En este módulo aprendes a pensar como quien ataca para trabajar para quien defiende: reconocer una red, encontrar sus puntos débiles, comprobar que son reales en un laboratorio preparado para ello y explicar cómo cerrarlos.

| Característica | Valor |
|---|---|
| **Duración** | **120 horas** (4 h semanales; 7 ECTS) · ≈ 40 h de teoría y 80 h de prácticas |
| **Resultados de aprendizaje** | 5 (RA1 a RA5). Consulta la [guía](/guia/ra-ce/) |
| **Profesorado** | Especialidad de **Informática** o de **Sistemas y Aplicaciones Informáticas** |
| **Laboratorio** | Máquinas virtuales aisladas: Kali Linux, Metasploitable 2, OWASP Juice Shop y DVWA en Docker, un punto de acceso Wi-Fi propio del aula |
| **Proyecto común** | [La auditoría autorizada de MiTienda](/guia/proyecto/) |

> [!CAUTION]
> Todo lo que se practica en este módulo se hace **solo en el laboratorio del aula** o en plataformas creadas para ser atacadas. Escanear, interceptar o entrar en un sistema ajeno **sin autorización expresa y por escrito** es delito (artículos 197 bis, 197 ter y 264 del Código Penal), aunque sea «solo para probar» o el sistema sea del propio centro. Antes de la primera práctica se firma el [compromiso del laboratorio](/guia/entorno/#5-compromiso-del-laboratorio).

## El hilo del módulo

```mermaid
flowchart LR
    A[Autorizar<br/>ética, ley, alcance<br/>y fases · UD01] --> B[Reconocer<br/>OSINT, escaneo<br/>e inventario · UD02]
    B --> C[Comprobar<br/>tráfico, intermediario<br/>y explotación · UD03]
    C --> D[Consolidar<br/>contraseñas, pivotaje<br/>y persistencia · UD04]
    B --> E[Auditar la web<br/>OWASP, proxy<br/>y herramientas · UD05]
    B --> F[Auditar el Wi-Fi<br/>cifrados, rojo y azul<br/>e informe · UD06]
    D --> G[Informe final<br/>y plan de corrección]
    E --> G
    F --> G
```

## Unidades didácticas

<div class="sad-cards">
  <div class="sad-card"><span class="sad-card-ra">RA1 · 20 h</span><h3>UD01 · Fundamentos, ética y ley</h3><p>Terminología, hacking frente a hacking ético y hacktivismo, Código Penal, autorización y alcance, fases de un ataque, vulnerabilidades (CVE, CVSS, CWE), tipos de ataque, Tor y herramientas de monitorización.</p><div class="sad-card-links"><a href="ud01-fundamentos/ud01-teoria/">Teoría</a> · <a href="ud01-fundamentos/ud01-practicas/">Prácticas</a> · <a href="ud01-fundamentos/ud01-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA3 · 18 h</span><h3>UD02 · Reconocimiento y escaneo</h3><p>Footprinting pasivo (OSINT, DNS, certificados), escaneo activo con Nmap, enumeración de servicios y cuentas, búsqueda de vulnerabilidades e inventario.</p><div class="sad-card-links"><a href="ud02-reconocimiento/ud02-teoria/">Teoría</a> · <a href="ud02-reconocimiento/ud02-practicas/">Prácticas</a> · <a href="ud02-reconocimiento/ud02-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA3 · 22 h</span><h3>UD03 · Tráfico y explotación en laboratorio</h3><p>Captura y análisis de tráfico, ataques de intermediario y cómo se detectan, explotación de servicios vulnerables, ingeniería social y escalada de privilegios.</p><div class="sad-card-links"><a href="ud03-explotacion/ud03-teoria/">Teoría</a> · <a href="ud03-explotacion/ud03-practicas/">Prácticas</a> · <a href="ud03-explotacion/ud03-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA4 · 18 h</span><h3>UD04 · Post-explotación y persistencia</h3><p>Administración remota, auditoría de contraseñas (diccionario, tablas rainbow, fuerza bruta), pivotaje entre redes y puertas traseras: cómo funcionan, cómo se detectan y cómo se limpian.</p><div class="sad-card-links"><a href="ud04-postexplotacion/ud04-teoria/">Teoría</a> · <a href="ud04-postexplotacion/ud04-practicas/">Prácticas</a> · <a href="ud04-postexplotacion/ud04-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA5 · 26 h</span><h3>UD05 · Auditoría de aplicaciones web</h3><p>Autenticación web, inventario del servicio, proxy de interceptación, OWASP Top 10:2025, pruebas manuales, automatización con Selenium y escáneres (ZAP, Nikto, sqlmap).</p><div class="sad-card-links"><a href="ud05-web/ud05-teoria/">Teoría</a> · <a href="ud05-web/ud05-practicas/">Prácticas</a> · <a href="ud05-web/ud05-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA2 · 16 h</span><h3>UD06 · Redes inalámbricas, equipo rojo y azul</h3><p>Modos de la tarjeta, WEP, WPA2 y WPA3, captura en el punto de acceso del aula, Bluetooth, RFID/NFC y Zigbee, ejercicio rojo contra azul e informe de auditoría.</p><div class="sad-card-links"><a href="ud06-inalambricas/ud06-teoria/">Teoría</a> · <a href="ud06-inalambricas/ud06-practicas/">Prácticas</a> · <a href="ud06-inalambricas/ud06-juego/">Juego</a></div></div>
</div>

## Tu progreso

Cada unidad tiene un **juego** con tres retos: quiz, parejas y caza de errores. Complétalos para ganar su medalla y subir de nivel. Las marcas se guardan solo en este navegador.

{{< progreso >}}

## Relación entre unidades y resultados de aprendizaje

| Unidad | RA1 | RA2 | RA3 | RA4 | RA5 | Horas |
|---|:-:|:-:|:-:|:-:|:-:|--:|
| UD01 Fundamentos, ética y ley | ● | | | | | 20 |
| UD02 Reconocimiento y escaneo | ○ | | ● | | ○ | 18 |
| UD03 Tráfico y explotación en laboratorio | | | ● | | | 22 |
| UD04 Post-explotación y persistencia | | | ○ | ● | | 18 |
| UD05 Auditoría de aplicaciones web | | | | | ● | 26 |
| UD06 Redes inalámbricas, equipo rojo y azul | | ● | | | | 16 |
| **Total** | | | | | | **120** |

● contribución principal · ○ contribución secundaria. El detalle por criterio está en [Resultados de aprendizaje y criterios de evaluación](/guia/ra-ce/).

> [!NOTE]
> El orden de las unidades no sigue el de los RA del Real Decreto: el Wi-Fi (RA2) se deja para el final porque reutiliza todo lo anterior y necesita el punto de acceso del aula, y la web (RA5) va antes porque es donde más vulnerabilidades reales aparecen.
