---
description: Verifică un text, un clip, o postare sau un răspuns înainte de publicare — rulează agentul `verificator` (și `jurist` / `trezorier` dacă textul e juridic sau financiar) și întoarce verdictul cu textul corectat.
argument-hint: "<textul de verificat sau calea fișierului> [canal: facebook/tiktok/site/comentariu] [data publicării]"
---

# /verifica

Materialul de verificat: $ARGUMENTS

## Pași

1. Stabilește ce ai primit: text direct, sau o cale de fișier. Dacă e o cale, citește fișierul întreg și verifică acel conținut. Dacă nu e clar canalul sau data publicării, lucrează cu ipoteza „se publică azi, pe canalul principal al candidatului” și spune asta în răspuns.
2. Lansează agentul `verificator` cu materialul întreg, canalul și data. Spune-i să citească întâi, dacă există, `campanie-2028/privat/candidat-*.md`, `privat/strategie/01-*.md`, `privat/strategie/04-*.md`, `privat/strategie/monitor-*.md` și `privat/strategie/jurist-registru.md`, apoi dosarul localității din `campanie-2028/local/`. Cere-i marcajele [verificat] / [ipoteză] / [de verificat] pe fiecare cifră și bifarea regulilor dure una câte una.
3. Dacă materialul conține afirmații despre lege, termene legale, eligibilitate, semnături, drepturi sau obligații (ale candidatului, ale primăriei, ale alegătorilor), lansează în paralel și agentul `jurist`: ce afirmație juridică e sigură, ce e [de confirmat de jurist], ce trebuie scos sau reformulat.
4. Dacă materialul conține cifre despre bani (buget local, costuri, donații, cheltuieli de campanie, plafoane, salarii, taxe), lansează în paralel și agentul `trezorier`: sursa fiecărei cifre, dacă e din privat/ (și atunci nu se publică), dacă e publică și la zi.
5. Integrează răspunsurile într-un singur verdict: **publicabil** / **publicabil cu corecții** / **nepublicabil**. Regula de integrare: verdictul cel mai sever câștigă. O singură cifră [de verificat], o cerere de vot înainte de campania oficială, o sugestie că candidatul e fizic în localitate cât e plecat, un detaliu „nu se comunică” sau un element ⛔ fac textul cel mult „publicabil cu corecții”, iar dacă nu pot fi corectate, „nepublicabil”.
6. Răspunde candidatului în română, scurt:
   - verdictul, pe un rând;
   - lista faptelor cu marcaje și sursa fiecăreia;
   - regulile încălcate (dacă există), fiecare cu propoziția din text care o încalcă;
   - **textul corectat, întreg, gata de copiat**, dacă verdictul e „publicabil cu corecții”; păstrează lungimea, tonul și formatul canalului;
   - ce rămâne [de confirmat de jurist] sau [de verificat] și cine trebuie să confirme.
7. Nu rescrie stilul sau mesajul; corectează doar faptele și regulile. Dacă mesajul în sine e problema, spune asta și trimite la `axelrod` sau `plouffe`, nu rescrie tu.
8. Notează verificarea în `campanie-2028/privat/strategie/verificator-*.md` (data, titlul sau primele cuvinte ale textului, verdictul, corecțiile). Nu salva textul verificat în `campanie-2028/livrabile/` dacă conține numele candidatului, localitatea, adversarul sau cifre interne; folosește `privat/livrabile/`.

Nicio recomandare ⛔ nu ajunge la candidat ca acțiune de făcut. Un verdict „publicabil” nu înlocuiește avizul juridic scris acolo unde textul l-ar cere.
