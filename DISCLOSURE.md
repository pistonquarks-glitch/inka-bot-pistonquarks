# INKA BOT — Divulgación pública de implementación

**Fecha y hora (ISO 8601, hora local Perú):** 2026-11-27T09:30:46-05:00

**Autor:** Rony Valverde / Piston Quarks

**Contacto:** https://pistonquarks.com · WhatsApp +51 930 640 071

---

## Objeto de la divulgación

Se deja constancia pública de la **implementación original** de un asistente de inteligencia artificial de Piston Quarks denominado **INKA BOT**, consistente en:

- Panel de escritorio con interfaz HUD y módulo esférico 3D que vibra y pulsa en sincronía con la voz sintetizada.
- Reproducción de respuesta con línea de tiempo real: avance, salto al segundo exacto, pausa, play y reinicio.
- Dictado por micrófono con Vosk offline, ganancia automática, espera de silencio y texto en vivo.
- Arquitectura de **pestañas hermanas**: una ventana, una pestaña por conversación de OpenCode, con enrutamiento por `sessionID`, vozdistinta por pestaña, historial de los últimos 20 mensajes y adjuntos de imágenes/vídeos.
- Puente con OpenCode mediante plugin local que envía únicamente el texto final del asistente, excluyendo razonamiento y llamadas a herramientas.

## Alcance

Esta divulgación acredita la autoría y la fecha de esta implementación concreta. **No reclama exclusividad sobre el nombre "INKA BOT" ni sobre "INKABOT"**, que pueden existir con anterioridad en otros usos.

## Prueba de fecha

El historial de este repositorio público (primer commit) constituye evidencia de divulgación fechada. El código fuente se mantiene en repositorio privado de Piston Quarks.
