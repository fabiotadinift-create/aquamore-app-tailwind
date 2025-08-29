# Aquamore – Allenamento Builder

Stack: React + Vite + Tailwind + jsPDF.

## Avvio locale
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```
La cartella `dist/` è l'output che Vercel pubblica automaticamente.

## Deploy su Vercel
- Crea una repo su GitHub e fai push di tutti i file.
- Su Vercel: **Add New → Project → Import da GitHub**.
- Framework: **Vite** (auto), Build command: `vite build`, Output dir: `dist`.
