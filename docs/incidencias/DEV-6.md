# DEV-6: [BUG-0018] El botón de compartir no responde en la vista móvil

- **Reporte de origen:** BUG-0018 (plataforma de Bug Management)
- **Plataforma:** web (vista móvil)
- **Urgencia:** alta
- **Reportó:** QA E2E

## Problema

En la vista móvil, al tocar el botón de compartir no ocurre nada. Lo esperado es que se abra el menú de compartir.

## Pasos para reproducir

1. Abrir la pantalla.
2. Tocar el botón de compartir.

## Análisis

- Este repositorio es un sandbox de pruebas: no contiene código de producto (solo `README.md` y configuración de CI).
- No existe ningún componente, vista móvil ni handler del botón de compartir que se pueda corregir aquí.
- La captura adjunta (`10002-captura.png`) es una imagen de un solo color, sin información útil para el diagnóstico.

## Siguientes pasos sugeridos (en el repositorio del frontend web)

- Revisar el handler `click`/`touch` del botón de compartir en la vista móvil: que esté registrado y que no lo bloquee otro elemento (overlay o `pointer-events`).
- Si se usa `navigator.share`, comprobar que existe y que se llama dentro de un gesto del usuario; si no existe, mostrar el menú alternativo.
- Revisar la consola del navegador en un viewport móvil al tocar el botón.

## Estado

Documentado. Sin cambios de código: el código afectado no está en este repositorio.
