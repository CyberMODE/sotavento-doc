# 🌬️ Sotavento — Documentación

> Telemetría, hardware, firmware y análisis de datos (Data Science) de un **parque eólico
> experimental** en Galicia.
> Proyecto final · **Data Science 2025** · Asociación Tecnolóxica A Industriosa.

**📖 Ver la documentación:** **<https://cybermode.github.io/sotavento-doc/>**
· 🇪🇸 [Español](https://cybermode.github.io/sotavento-doc/es.html)
· 🏴󠁥󠁳󠁧󠁡󠁿 [Galego](https://cybermode.github.io/sotavento-doc/gl.html)
· 🇬🇧 [English](https://cybermode.github.io/sotavento-doc/en.html)

---

## Qué es

El **Parque Eólico Experimental de Sotavento** reúne aerogeneradores de 5 fabricantes, y
cada uno "habla" su propio protocolo SCADA por una línea serie **RS-232**. Este proyecto
lleva ese control —hoy atado a un PC con Windows 98/XP— a un sistema **moderno, fiable y
accesible desde cualquier dispositivo**, y aprovecha todos los datos para **optimizar la
operación** (viento, precio de la energía y mantenimiento).

De la trama serie de cada turbina a un dashboard en tiempo real y modelos de predicción de
viento: un sistema construido de extremo a extremo —**hardware propio** (KiCad + Raspberry
Pi Pico W), **firmware** MicroPython, **protocolo** versionado, **backend** FastAPI +
MariaDB y toda la **analítica de datos**.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| [`index.html`](index.html) | Portada — elige idioma |
| [`es.html`](es.html) | Documentación completa (español) |
| [`gl.html`](gl.html) | Documentación completa (galego) |
| [`en.html`](en.html) | Full documentation (English) |

Los HTML son **autocontenidos** (CSS e imágenes embebidas en base64): se abren directamente
en cualquier navegador, sin conexión ni dependencias externas.

## Qué cubre la documentación

- **Contexto y motivación** — sustituir el PC Windows 98/XP; optimizar por precio de la energía; el sector eólico gallego.
- **Hardware** — el «Nodo»: placas propias en KiCad, transceptor MAX3232, fresado CNC, caja impresa en 3D.
- **Firmware** — MicroPython en la Pico W: captura de tramas, envío por lotes, OTA con rollback.
- **Protocolo** — contrato versionado Nodo↔Backend (endpoints, JSON Schema, SemVer).
- **Backend & web** — FastAPI + MariaDB, dashboard en tiempo real, PWA, i18n.
- **Data Science** — *fitting* (curva Cp), ML de viento (ensemble / stacking / LSTM), probabilidad, densidad del error, *transforms*, y mantenimiento predictivo.

## Publicación

El sitio se sirve con **GitHub Pages** desde la rama `main` (raíz). Para actualizar la web,
edita los HTML y haz `git push`; GitHub Pages se reconstruye solo en ~1 minuto.

---

## English

Documentation for the **Sotavento** project — an experimental wind farm in Galicia — built
as the **Data Science 2025** capstone at *Asociación Tecnolóxica A Industriosa*. From each
turbine's RS-232 serial line to a real-time dashboard and wind-forecasting models: custom
hardware, firmware, a versioned protocol, a FastAPI/MariaDB backend and the full data
analytics. Read it here: **<https://cybermode.github.io/sotavento-doc/en.html>**.

---

© 2026 · Asociación Tecnolóxica A Industriosa
