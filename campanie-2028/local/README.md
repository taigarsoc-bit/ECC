# Localizarea: analiza localității

Baza de cunoaștere e generală. Înainte de deciziile reale, campania trebuie adaptată la localitate. Agentul `crosby` conduce analiza, cu `messina` pentru date și `rove` pentru secții.

## Ce trebuie să știm de la candidat

1. Localitatea (municipiu, oraș sau comună) și județul.
2. Dacă e primar în funcție sau challenger.
3. Partid, alianță sau independent.
4. Bugetul estimat și sursele lui.
5. Echipa existentă (oameni, voluntari, experiență).
6. Notorietatea actuală și biografia publică.

## Ce se adună (doar din surse publice)

- Rezultatele alegerilor locale din 2016, 2020 și 2024 pe secții de votare (AEP, BEC) și prezența pe secții.
- Rezultatele prezidențialelor din 2024–2025 și ale europarlamentarelor pe secții, pentru orientarea politică a cartierelor.
- Date INS: populație, vârstă, migrație.
- Bugetul local, investițiile, hotărârile consiliului local, achizițiile publice (SEAP), rapoartele Curții de Conturi.
- Presa locală: temele principale și conflictele din ultimii 4 ani.
- Candidații probabili, partidele și coalițiile posibile.

## Ce rezultă

Fișierele se salvează în acest folder:

- `profil-localitate.md` — date de bază și temele locale;
- `harta-sectiilor.md` — secțiile pe categorii (fortăreață, câmp de luptă, pierdută) și ținte de prezență;
- `numarul-victoriei.md` — scenarii de prezență și voturile necesare;
- `adversari.md` — profilul adversarilor din surse publice;
- `program-local.md` — problemele concrete, soluțiile, costurile și finanțarea.

Nu se colectează date personale despre alegători fără temei legal: analiza pe secții folosește doar date agregate publice.

## Structura reală a dosarelor

Fișierele se salvează în `local/<localitate>/`. Structura folosită până acum: `00-dosar-<localitate>.md` (sinteza), `01-istoric-electoral.md`, `02-populatie-economie-buget.md`, `03-actori-politici-adversari.md`. Numele mai vechi (profil-localitate.md, harta-sectiilor.md, numarul-victoriei.md, adversari.md, program-local.md) sunt echivalente și pot fi secțiuni în aceste fișiere. Dacă dosarul localității dezvăluie ținta unei candidaturi neanunțate, se mută în `privat/local/` [decizie a candidatului].
