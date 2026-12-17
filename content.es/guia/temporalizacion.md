---
title: "Temporalización"
weight: 3
bookToc: true
---

# Temporalización

En la Comunitat Valenciana el módulo tiene **120 horas**, a razón de **4 horas semanales** durante unas 30 semanas. Lo ideal son **dos sesiones de 2 horas**: la primera para la teoría y la práctica guiada, la segunda para la práctica autónoma o el proyecto. En sesiones de 55 minutos, cada práctica guiada ocupa dos sesiones seguidas.

| Unidad | RA | Teoría | Prácticas | Total | Semanas (4 h/sem) |
|---|---|--:|--:|--:|---|
| [UD01 Fundamentos, ética y ley](/ud01-fundamentos/) | RA1 | 8 h | 12 h | 20 h | 1-5 |
| [UD02 Reconocimiento y escaneo](/ud02-reconocimiento/) | RA3 | 6 h | 12 h | 18 h | 6-9 |
| [UD03 Tráfico y explotación en laboratorio](/ud03-explotacion/) | RA3 | 7 h | 15 h | 22 h | 10-15 |
| [UD04 Post-explotación y persistencia](/ud04-postexplotacion/) | RA4 | 6 h | 12 h | 18 h | 16-19 |
| [UD05 Auditoría de aplicaciones web](/ud05-web/) | RA5 | 8 h | 18 h | 26 h | 20-26 |
| [UD06 Redes inalámbricas, equipo rojo y azul](/ud06-inalambricas/) | RA2 | 5 h | 11 h | 16 h | 27-30 |
| **Total** | | **40 h** | **80 h** | **120 h** | **30** |

## Coordinación con otros módulos

| Semana | Aquí | En el resto del curso |
|---|---|---|
| 1-2 | Ética, Código Penal y autorización (UD01) | [Normativa](https://lorenalresusta.github.io/Normativa-Seguridad/), UD03: delitos informáticos y responsabilidad penal |
| 6-9 | Reconocimiento y escaneo (UD02) | [Incidentes](https://lorenalresusta.github.io/Incidentes-Seguridad/), UD02: el SIEM detecta esos mismos escaneos |
| 10-15 | Intermediario y explotación (UD03) | Bastionado: segmentación, cortafuegos y parches que cierran lo encontrado |
| 20-26 | Auditoría web (UD05) | Puesta en producción segura: el mismo OWASP Top 10 visto desde quien programa |
| 27-30 | Rojo contra azul (UD06) | Incidentes, UD04: el equipo azul aplica sus playbooks de respuesta |

> [!TIP]
> Si el laboratorio se comparte con Incidentes de ciberseguridad, aprovecha la UD02 y la UD03 para un ejercicio conjunto: un grupo lanza el escaneo desde `kali` y el otro lo ve aparecer en Wazuh. Es la mejor forma de entender que cada técnica ofensiva deja huella.
