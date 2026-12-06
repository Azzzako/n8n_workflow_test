# DEV-10: [BUG-0022] El botón de compartir no responde en la vista móvil

- **Reporte de origen:** BUG-0022 (plataforma de Bug Management)
- **Plataforma:** web (vista móvil)
- **Urgencia:** alta
- **Reportó:** QA E2E
- **Relacionado:** posible duplicado de [DEV-8](DEV-8.md) (BUG-0020), con la misma descripción.

## Problema

Al tocar el botón de compartir en la vista móvil no ocurre nada. Lo esperado es que se abra el menú de compartir.

## Pasos para reproducir

1. Abrir la pantalla.
2. Tocar el botón de compartir.

## Estado del análisis

- Este repositorio es un sandbox sin código de producto: no contiene la vista móvil ni el handler del botón de compartir, así que no se puede aplicar la corrección aquí.
- El ticket no indica qué pantalla concreta falla ni el navegador o dispositivo usado (el campo "Entorno" está vacío).
- La captura adjunta (`10004-captura.png`) es una imagen de 1x1 píxel y no aporta información.

## Siguientes pasos sugeridos (en el repositorio del frontend)

1. Confirmar si es el mismo fallo que DEV-8 y, si es así, unificar ambos tickets.
2. Confirmar qué pantalla y qué navegador o dispositivo móvil reproducen el fallo.
3. Revisar el handler del botón de compartir en la vista móvil:
   - que el evento (`click`/`touch`) esté enlazado en el layout móvil y no solo en el de escritorio;
   - que ningún elemento superpuesto (z-index, overlay) intercepte el toque;
   - si usa `navigator.share`, que se llame desde un gesto del usuario y en contexto seguro (HTTPS), y que haya un menú alternativo cuando la API no esté disponible;
   - que no haya errores en la consola al tocar el botón.
4. Añadir o ajustar una prueba E2E en viewport móvil que toque "compartir" y compruebe que se abre el menú.
