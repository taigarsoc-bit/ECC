---
description: Convoacă „Consiliul” tuturor celor 12 agenți-masterminds pe o singură decizie de campanie și produce un memo de decizie.
argument-hint: "<decizia de luat, cu opțiunile dacă există>"
---

# /consiliu

Decizia de luat: $ARGUMENTS

## Procedura

Urmează procedura „Consiliul” descrisă în `campanie-2028/01-masterminds/sinteza.md`:

1. **Formularea deciziei.** Scrie decizia într-o frază și opțiunile (A, B, C). Notează ce informații lipsesc despre localitate (`campanie-2028/local/`).
2. **Filtrul legal.** Elimină din start orice opțiune ⛔. Marchează opțiunile ⚠️ cu riscul lor.
3. **Opiniile.** Lansează în paralel toți cei 12 agenți (`plouffe`, `axelrod`, `carville`, `atwater`, `rove`, `messina`, `parscale`, `ailes`, `luntz`, `conway`, `crosby`, `wiles`). Fiecare dă: opțiunea preferată, argumentul principal din metoda lui (cu sursa din dosar), cel mai mare risc, ce test ieftin ar decide.
4. **Avocatul diavolului.** Cere agentului cu opinia cea mai diferită de majoritate să atace opțiunea majoritară.
5. **Ponderarea.** Dă pondere mai mare agenților a căror specialitate e direct în cauză (de ex. `rove` și `messina` pentru mobilizare, `ailes` pentru dezbateri, `crosby` pentru orice adaptare locală).
6. **Decizia.** `plouffe` scrie memoul: decizia, de ce, voturile pe scurt, dezacordurile, testul de confirmare și criteriul de abandon (când renunțăm).
7. **Salvarea.** Salvează memoul în `campanie-2028/livrabile/AAAA-LL-ZZ-consiliu-<subiect>.md` și dă candidatului rezumatul în română.
