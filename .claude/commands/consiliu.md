---
description: Convoacă „Consiliul” tuturor celor 12 agenți-masterminds pe o singură decizie de campanie și produce un memo de decizie.
argument-hint: "<decizia de luat, cu opțiunile dacă există>"
---

# /consiliu

Decizia de luat: $ARGUMENTS

## Procedura

Urmează procedura „Consiliul” descrisă în `campanie-2028/01-masterminds/sinteza.md`:

1. **Formularea deciziei.** Scrie decizia într-o frază și opțiunile. Citește întâi `campanie-2028/privat/strategie/01-*.md` și `04-*.md` (dacă există) ca să nu redeschizi decizii deja luate; dacă decizia le schimbă, spune explicit ce decizie veche se înlocuiește. Notează ce lipsește din privat/ și din local/.
2. **Filtrul legal.** Elimină din start orice opțiune ⛔. Marchează opțiunile ⚠️ cu riscul lor.
3. **Opiniile.** Lansează în paralel toți cei 12 agenți (`plouffe`, `axelrod`, `carville`, `atwater`, `rove`, `messina`, `parscale`, `ailes`, `luntz`, `conway`, `crosby`, `wiles`). Fiecare dă: opțiunea preferată, argumentul principal din metoda lui (cu sursa din dosar), cel mai mare risc, ce test ieftin ar decide.
4. **Avocatul diavolului.** Cere agentului cu opinia cea mai diferită de majoritate să atace opțiunea majoritară.
5. **Ponderarea.** Dă pondere mai mare agenților a căror specialitate e direct în cauză (de ex. `rove` și `messina` pentru mobilizare, `ailes` pentru dezbateri, `crosby` pentru orice adaptare locală).
6. **Decizia.** `plouffe` scrie memoul: decizia, de ce, voturile pe scurt, dezacordurile, testul de confirmare și criteriul de abandon (când renunțăm).
7. **Salvarea.** Memoul cu date interne (cifre, nume, calendar real) se salvează în `campanie-2028/privat/livrabile/AAAA-LL-ZZ-consiliu-<subiect>.md`; în `campanie-2028/livrabile/` (public) rămâne doar o versiune fără nume, localitate și cifre interne, sau nimic.
