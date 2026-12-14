# Cookiamo

App per pianificare i pasti della settimana: sceglie poche ricette che condividono gli ingredienti, crea la lista della spesa dentro un tetto di spesa e importa ricette da reel Instagram e da foto con Gemini.

È una web app installabile (PWA): tutti i dati restano sul telefono.

## File

- `index.html`: l'app
- `manifest.webmanifest`: nome, icone e voce "Condividi → Cookiamo" su Android
- `sw.js`: fa funzionare l'app anche offline
- `icon-*.png`, `apple-touch-icon.png`: icone

## Aggiornare l'app

Dopo aver modificato i file, cambia `VERSION` in `sw.js` (per esempio da `cookiamo-1` a `cookiamo-2`). Al successivo avvio i telefoni scaricano la versione nuova.
