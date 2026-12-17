---
title: "Cómo son las prácticas"
weight: 6
bookToc: true
---

# Cómo son las prácticas y cómo se evalúan

Cada práctica tiene dos caras: **comprobar** que una vulnerabilidad existe en el laboratorio y **explicar cómo se corrige y cómo se detecta**. Una práctica sin la parte defensiva está incompleta, aunque la «intrusión» haya salido bien.

## 1. Tipos de práctica

| Tipo | Qué es | Cómo se trabaja |
|---|---|---|
| **Guiada** | El procedimiento paso a paso. Su objetivo es aprender la técnica. | En clase. Se comprueba al final con la lista de comprobación. |
| **Autónoma** | Un problema parecido sin el procedimiento. Su objetivo es aplicar la técnica. | Individual. Se entrega y se evalúa. |
| **Reto** | Un objetivo del laboratorio sin pistas, al estilo de una competición CTF. | Opcional o para subir nota. Se defiende oralmente. |
| **Proyecto** | Una parte de la auditoría de MiTienda. | Por equipos. Forma parte del informe final. |

La dificultad se indica con tres puntos: ●○○ básico, ●●○ intermedio y ●●● avanzado.

## 2. Estructura de una práctica

{{< practica num="X.Y" tipo="Guiada" duracion="Tiempo orientativo" nivel="2" ra="RAx: criterios" entorno="Máquinas y herramientas" entrega="Qué hay que entregar" >}}

1. **Objetivo.** Qué competencia se desarrolla.
2. **Desarrollo** (guiadas) o **Enunciado** (autónomas, retos y proyecto).
3. **Defensa.** Cómo se corrige y qué huella deja en los registros.
4. **Comprobación.** Lo que debe cumplir el resultado.
5. **Errores habituales**, cuando los hay.

## 3. Normas para las entregas

- Cada hallazgo lleva **evidencia** (captura o salida de consola recortada), **riesgo** (CVSS 4.0 y su vector), **impacto para MiTienda** y **corrección**.
- Las capturas muestran la IP del laboratorio y la hora: así se ve que la prueba se hizo dentro del alcance.
- Nunca se entregan contraseñas en claro de nada que no sea el laboratorio.
- Si usas una herramienta de IA para redactar, indícalo. La evidencia técnica tiene que ser tuya.

## 4. Rúbrica de las prácticas entregables

| Criterio | Peso | Excelente (10) | Adecuado (6-8) | Insuficiente (0-4) |
|---|--:|---|---|---|
| **Método y alcance** | 20 % | Sigue la metodología, respeta el alcance y lo documenta | Algún paso sin justificar | Sale del alcance o no hay método |
| **Corrección técnica** | 30 % | Hallazgo confirmado, sin falsos positivos, con causa raíz | Hallazgo correcto sin explicar la causa | Falso positivo o sin evidencia |
| **Defensa y detección** | 25 % | Corrección concreta y verificada, y qué registro lo detecta | Corrección genérica | Sin corrección |
| **Riesgo** | 10 % | CVSS bien calculado y adaptado a MiTienda | CVSS copiado sin adaptar | Sin valoración |
| **Comunicación** | 15 % | Entiende el informe quien no es técnico; defiende cada decisión | Comprensible con esfuerzo | Lista de salidas de herramientas |

## 5. Evaluación del módulo

| Instrumento | Peso | RA |
|---|--:|---|
| Pruebas prácticas por unidad (en el laboratorio, con máquina nueva) | 30 % | RA1-RA5 |
| Prácticas autónomas y retos | 30 % | RA1-RA5 |
| **Proyecto: auditoría de MiTienda**, informe y presentación | 40 % | RA1-RA5 |

Para aprobar se necesita al menos un 5 en cada RA. **Salir del alcance autorizado** en una práctica o prueba supone la calificación de 0 en esa actividad y se comunica al equipo docente, igual que pasaría con un contrato real.
