---
description: Întreabă echipa de campanie „Primar 2028” — trimite întrebarea la 1–4 agenți potriviți, iar plouffe integrează răspunsul.
argument-hint: "<întrebarea sau decizia de campanie>"
---

# /campanie

Întrebarea candidatului: $ARGUMENTS

## Pași

1. Citește `campanie-2028/README.md` ca să știi ce agenți există și de ce se ocupă fiecare (12 agenți-masterminds și 5 roluri funcționale).
2. Alege 1–4 agenți potriviți pentru întrebare (vezi tabelul de mai jos). Dacă întrebarea e generală sau de planificare, include mereu `plouffe`.
3. Lansează agenții aleși în paralel și dă-le întrebarea întreagă plus contextul: dacă există `campanie-2028/privat/`, trimite-i să citească întâi `privat/candidat-*.md`, `privat/strategie/01-*.md`, `privat/strategie/04-*.md` și fișa lor `privat/strategie/<agent>-*.md`; apoi contextul din `campanie-2028/local/`. Spune-le să nu întrebe ce e deja acolo.
4. Cere-i lui `plouffe` (sau fă tu, dacă `plouffe` era deja printre ei) să integreze răspunsurile într-o singură recomandare: ce facem, cine, până când, cât costă, cum măsurăm, riscuri (✅/⚠️/⛔).
5. Răspunde candidatului în română, scurt, cu recomandarea integrată și cu dezacordurile importante dintre agenți, dacă există.
6. Dacă rezultatul e un document de lucru, salvează-l în `campanie-2028/livrabile/AAAA-LL-ZZ-campanie-<subiect>.md`.
7. Înainte de a da răspunsul candidatului, verifică lista „Ce NU facem” din `privat/strategie/01-*.md`: nimic de acolo nu ajunge ca acțiune de făcut.

## Cine se ocupă de ce

| Agent | Specialitate |
|---|---|
| `plouffe` | plan, buget, organizare, integrare |
| `axelrod` | mesaj, poveste, discursuri |
| `carville` | reacție rapidă, crize |
| `atwater` | adversar, contrast, apărare împotriva murdăriilor |
| `rove` | mobilizare, secții de votare, ziua votului |
| `messina` | date, modele, teste, CRM |
| `parscale` | digital, rețele sociale, canale proprii |
| `ailes` | TV, dezbateri, imagine |
| `luntz` | cuvinte, încadrare, focus grupuri |
| `conway` | sondaje, segmente de alegători |
| `crosby` | primării, România, program local |
| `wiles` | campaniile lui Trump, disciplină de challenger |
| `jurist` | întrebări juridice deschise, termene legale, [de confirmat de jurist] |
| `trezorier` | bani, mandatar financiar, plafoane, raportare AEP |
| `coordonator` | sarcini pentru echipa locală, agenda săptămânală, dovezi |
| `monitor` | actele publice ale primăriei, achiziții, buget, adversar |
| `verificator` | verificare de fapte și reguli înainte de publicare (vezi `/verifica`) |

Nicio recomandare ⛔ nu ajunge la candidat ca acțiune de făcut.
