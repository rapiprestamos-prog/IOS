# Calculadora de Préstamos · iPhone

Cotizador de préstamos (agregado, descontado, sobre saldo y Préstamo Personal Agregado) igual al SIF, con tabla de letras en PDF.

## Instalar en el iPhone

1. Abre en **Safari**: https://rapiprestamos-prog.github.io/IOS/
2. Toca **Compartir** (el cuadro con la flecha hacia arriba).
3. Elige **Agregar a pantalla de inicio** → **Agregar**.

Queda un ícono "Préstamos" en la pantalla de inicio. Abre a pantalla completa y funciona sin internet.

El botón **Descargar PDF** abre el menú de compartir del iPhone: Guardar en Archivos, WhatsApp, correo, etc.

## Archivos

- `index.html` — la calculadora
- `manifest.json`, `apple-touch-icon.png`, `icon-*.png` — nombre e ícono de la app
- `sw.js` — guarda la app para usarla sin internet (al publicar cambios, sube el número de `VERSION`)
- `lib/` — generador de PDF (jsPDF 2.5.1 y jspdf-autotable 3.8.2)
