# Cero Vueltas · Cuenca

App web para preparar gestiones antes de salir de casa (Cuenca, Ecuador): lista de verificación por gestión, escáner de fechas de vencimiento y registro personal de obstáculos.

- **Privacidad:** no hay cuentas ni servidor. Todo se guarda en el navegador del usuario (`localStorage`). Las fotos se leen en el dispositivo con Tesseract.js y no se envían.
- **Requisitos:** son ejemplos orientativos, no información oficial. La app lo indica en cada guía.
- **Instalable (PWA):** `manifest.webmanifest` + `sw.js` (funciona sin internet después de la primera visita).

## Archivos
- `index.html` — la app completa (HTML, CSS y JS).
- `vendor/` — Tesseract.js 6.0.1 con el idioma español incluido (licencia Apache 2.0). Se carga solo al usar el escáner.
- `icons/` — íconos de la app instalable.
- `original/CeroVueltas.html` — archivo original generado por Codex (no se publica).

## Probar en la Mac
```bash
cd ~/Documents/Proyectos/cero-vueltas && python3 -m http.server 8765
```
y abrir http://127.0.0.1:8765

## Pendiente (requiere servidor, costos o revisión legal)
Asistente conversacional con IA, comunidad en tiempo real, cuentas de usuario y requisitos verificados con fuentes oficiales.
