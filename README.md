# Logomedo — Landing page

Jednostavna statička landing stranica za **Logomedo**, logopedski kabinet u Velikoj Gorici.

## Sadržaj

- `index.html` — struktura stranice (hero, usluge, o nama, kako radimo, kontakt)
- `styles.css` — stilovi (responzivno, topla i prijateljska paleta)
- `script.js` — mobilni izbornik, godina u podnožju, validacija kontakt obrasca

## Pokretanje lokalno

Nije potreban build korak. Otvorite `index.html` u pregledniku ili pokrenite lokalni server:

```bash
python3 -m http.server 8000
# pa otvorite http://localhost:8000
```

## Objava (GitHub Pages)

1. Settings → Pages
2. Source: `Deploy from a branch`
3. Branch: `main` / root → Save

## To-do / sljedeći koraci

- [ ] Zamijeniti placeholder kontakt podatke (telefon, e-mail, adresa)
- [ ] Spojiti kontakt obrazac na stvarni servis (npr. Formspree ili backend)
- [ ] Dodati prave fotografije / logo umjesto emoji ilustracija
- [ ] Dodati Google Maps lokaciju i favicon
