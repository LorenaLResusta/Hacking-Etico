---
title: "El curso de especialización"
weight: 7
bookToc: true
---

# El curso de especialización en Ciberseguridad en entornos de las tecnologías de la información

El [Real Decreto 479/2020, de 7 de abril](https://www.boe.es/boe/dias/2020/05/13/pdfs/BOE-A-2020-4963.pdf), establece este curso de especialización de **grado superior** (43 ECTS). En la Comunitat Valenciana su currículo está en el **Decreto 95/2026, de 19 de junio**, y se imparte en **720 horas**. Pueden acceder quienes tengan el título de Técnico Superior en **Administración de Sistemas Informáticos en Red**, **Desarrollo de Aplicaciones Multiplataforma**, **Desarrollo de Aplicaciones Web**, **Sistemas de Telecomunicaciones e Informáticos** o **Mantenimiento Electrónico**.

## Los seis módulos

| Código | Módulo | Horas (CV) | ECTS | Especialidad del profesorado |
|---|---|--:|--:|---|
| 5021 | Incidentes de ciberseguridad | 120 | 9 | Informática; Sistemas Electrónicos; Sistemas Electrotécnicos y Automáticos |
| 5022 | Bastionado de redes y sistemas | 210 | 10 | Sistemas y Aplicaciones Informáticas; Equipos Electrónicos |
| 5023 | Puesta en producción segura | 120 | 7 | Sistemas y Aplicaciones Informáticas |
| 5024 | Análisis forense informático | 120 | 7 | Sistemas y Aplicaciones Informáticas |
| 5025 | **Hacking ético** | 120 | 7 | Informática; Sistemas Electrónicos; Sistemas Electrotécnicos y Automáticos |
| 5026 | Normativa de ciberseguridad | 30 | 3 | Informática; Sistemas Electrónicos; Sistemas Electrotécnicos y Automáticos |

## Cómo encajan

```mermaid
flowchart LR
    H[5025 Hacking ético<br/>encontrar y demostrar<br/>vulnerabilidades] --> B[5022 Bastionado<br/>cerrarlas en redes<br/>y sistemas]
    H --> P[5023 Producción segura<br/>no programarlas<br/>en la web]
    H --> I[5021 Incidentes<br/>detectar los ataques<br/>que se aprenden aquí]
    N[5026 Normativa<br/>autorización y<br/>límites legales] --> H
    H --> F[5024 Forense<br/>reconocer las huellas<br/>de cada técnica]
```

**Hacking ético** es el módulo que **mide**: dice qué falla en una organización y cuánto importa. El resto del curso usa ese resultado para corregir, detectar o investigar.

| Lo que haces aquí | Dónde se aplica |
|---|---|
| Autorización, alcance y Código Penal (UD01) | Normativa: delitos informáticos y responsabilidad de la empresa |
| Escaneo y enumeración (UD02) | Incidentes: reglas del SIEM y del IDS que los detectan |
| Intermediario y explotación (UD03) | Bastionado: segmentación, cifrado del tráfico y gestión de parches |
| Contraseñas y persistencia (UD04) | Forense: dónde buscar las huellas de un intruso |
| OWASP Top 10 (UD05) | Puesta en producción segura: código que no tiene esos fallos |
| Rojo contra azul e informe (UD06) | Incidentes: respuesta y lecciones aprendidas |

## Qué traes de ASIR, DAM o DAW

| Si vienes de | Ya conoces | Aquí lo usas para |
|---|---|---|
| ASIR | Redes, servicios y [Seguridad y Alta Disponibilidad](https://lorenalresusta.github.io/Seguridad-y-Alta-Disponibilidad/) | Reconocer servicios, interceptar tráfico y comprobar cortafuegos |
| DAM / DAW | Bases de datos, HTTP, sesiones y formularios | Entender por qué una consulta sin parámetros es una inyección SQL |

Al final de cada página, el bloque **Conecta con otras asignaturas** te lleva a lo mismo en su versión más básica y en la más avanzada.
