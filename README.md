# Kuchyně CHLAĎÁK

Web o domácím vaření: recepty s videi z YouTube, ukázky hotových jídel, postupy a formulář pro vzkazy s fotkou.

## Úpravy

Vše je v souboru `index.html`:

- **Odkazy na sociální sítě**: na začátku skriptu v objektu `SOCIAL` (Instagram, Facebook, YouTube).
- **Recepty**: pole `R`. U receptu doplňte `yt:"ID_VIDEA"` (část odkazu za `watch?v=`), video se pak přehraje přímo na stránce.
- **Postupy**: pole `T`.
- **Galerie**: pole `G`.

## Vzkazy

Formulář `vzkaz` využívá Netlify Forms. Vzkazy i přiložené fotky najdete v Netlify v sekci **Forms**. Upozornění e-mailem si nastavíte v **Forms → Form notifications**.
