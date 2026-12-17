---
title: "Proyecto: auditoría de MiTienda"
weight: 5
bookToc: true
---

# Proyecto transversal: la auditoría autorizada de MiTienda

**MiTienda** es la tienda en línea ficticia que aparece en todo el curso: en [Incidentes](https://lorenalresusta.github.io/Incidentes-Seguridad/guia/proyecto/) tiene un CSIRT y en [Normativa](https://lorenalresusta.github.io/Normativa-Seguridad/guia/proyecto/) un sistema de cumplimiento. Aquí la dirección contrata a vuestro equipo para una **prueba de intrusión** antes de la campaña de Navidad. El laboratorio del aula es su copia de pruebas.

## 1. El encargo

| Elemento | Valor en el laboratorio |
|---|---|
| Cliente | MiTienda, S. L. (ficticia), 45 personas, tienda en línea y almacén |
| Dominio | `mitienda.example` (el dominio `.example` está reservado para ejemplos y no existe) |
| Zona expuesta | `192.168.56.42` (`puente`) y `192.168.56.43` (`web`) |
| Intranet | `10.10.20.0/24`, solo si se llega desde la zona expuesta |
| Fuera de alcance | La red del centro, Internet, `kali` de otros equipos, cualquier denegación de servicio |
| Tipo | Caja gris: se conoce el rango de red y una cuenta de cliente de la tienda |
| Ventana | Horario de clase. Contacto de emergencia: el profesorado |

## 2. Entregables

| Entregable | Unidad | Contenido |
|---|---|---|
| Carta de autorización y reglas de enfrentamiento | UD01 | Alcance, exclusiones, horario, contactos, qué hacer si se encuentra algo grave |
| Inventario de activos | UD02 | Equipos, servicios, versiones, cuentas y vulnerabilidades candidatas |
| Hallazgos de red y sistemas | UD03 y UD04 | Cada hallazgo con evidencia, riesgo CVSS y corrección |
| Hallazgos de la aplicación web | UD05 | Mapeados a OWASP Top 10:2025 y a CWE |
| Informe final y presentación | UD06 | Resumen ejecutivo, informe técnico, plan de corrección priorizado, retest |

{{< descarga "recursos/guia/plantilla-informe.md" >}}

## 3. Organización

- Equipos de **tres personas**: coordinación e informe, red y sistemas, web.
- Repositorio **privado** `auditoria-mitienda-<equipo>` con acceso del profesorado. Nada de evidencias en repos públicos.
- Cada hallazgo es un fichero `hallazgos/H-xx.md` con la plantilla del informe. El informe final se monta a partir de ellos.
- Presentación final de **15 minutos** ante la «dirección» (el resto de la clase): sin jerga, con el riesgo para el negocio y lo que cuesta corregirlo.
