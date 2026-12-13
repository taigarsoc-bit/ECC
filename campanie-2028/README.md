# Campania „Primar 2028”: baza de cunoaștere și echipa de agenți

Această bază de cunoaștere și cei 12 agenți ajută la construirea unei campanii pentru primărie la alegerile locale din România, în 2028. Cunoașterea vine din campaniile prezidențiale americane, din psihologia persuasiunii, din industria datelor electorale și din cazuri românești. Totul e adaptat la o primărie.

Starea informațiilor: 10 decembrie 2026.

## Cum se folosește

- **O întrebare de campanie:** `/campanie <întrebarea>`. Întrebarea merge la 1–4 agenți potriviți, iar `plouffe` integrează răspunsul.
- **O decizie mare:** `/consiliu <decizia>`. Toți cei 12 agenți dau o opinie, apoi rezultă un memo de decizie.
- **Un singur expert:** numește agentul direct, de exemplu „Întreabă-l pe `ailes` cum mă pregătesc pentru dezbatere”.
- **Primul pas recomandat:** analiza localității, după procedura din [local/README.md](local/README.md).

## Echipa

Fiecare agent e construit pe metodele documentate ale unui strateg real. Nu este persoana reală și nu vorbește în numele ei.

| Agent | Modelat pe | Ce a făcut strategul | Specialitatea agentului |
|---|---|---|---|
| `plouffe` | David Plouffe | managerul campaniei Obama 2008 | director de campanie, plan, buget, integrare |
| `axelrod` | David Axelrod | strategul-șef al lui Obama | mesaj, poveste, discursuri |
| `carville` | James Carville | strategul lui Clinton în 1992 | reacție rapidă, crize |
| `atwater` | Lee Atwater | managerul campaniei Bush 1988 | contrast, cercetarea adversarului, apărare |
| `rove` | Karl Rove | strategul lui Bush în 2000 și 2004 | mobilizare, secții de votare, ziua votului |
| `messina` | Jim Messina | managerul campaniei Obama 2012 | date, modele, teste, CRM |
| `parscale` | Brad Parscale | șeful digital al lui Trump în 2016 | digital, rețele sociale, canale proprii |
| `ailes` | Roger Ailes | consilier media pentru Nixon, Reagan și Bush | TV, dezbateri, imagine |
| `luntz` | Frank Luntz | specialist republican în sondaje și limbaj | cuvinte, încadrare, focus grupuri |
| `conway` | Kellyanne Conway | managera campaniei Trump 2016 | sondaje, segmente de alegători |
| `crosby` | Lynton Crosby | strategul lui Boris Johnson la Primăria Londrei | primării, România, program local |
| `wiles` | Susie Wiles | managera campaniei Trump 2024 | campaniile lui Trump, disciplină de challenger |

### Roluri funcționale

Cinci agenți nu sunt modelați pe o persoană reală; sunt roluri de lucru ale campaniei, cu aceleași reguli și același format ca restul echipei.

| Agent | Rol | Specialitatea agentului |
|---|---|---|
| `jurist` | jurist electoral și de campanie (nu înlocuiește avocatul real) | întrebări juridice deschise cu referința legală, termene, marcajul [de confirmat de jurist] |
| `trezorier` | trezorier și mandatar financiar | Legea 334/2006, două conturi, țintă lunară, raport lunar, rezerva ultimelor 10 zile, alarme la prag |
| `coordonator` | coordonator de operațiuni la distanță | sarcini pentru echipa locală (cine, ce, până când, cu ce dovadă), agenda săptămânală, continuitate |
| `monitor` | monitorizarea adversarului și a actelor publice | hotărâri de consiliu, achiziții publice, buget, presă locală; raport lunar cu sursă și dată |
| `verificator` | verificator de fapte și de reguli înainte de publicare | marcaje [verificat]/[ipoteză]/[de verificat]; verdict publicabil / cu corecții / nepublicabil (comanda `/verifica`) |

Fișierele agenților sunt în `.claude/agents/`, iar comenzile în `.claude/commands/`.

## Ce conține baza de cunoaștere

Fiecare domeniu are trei fișiere: `sinteza.md` (rezumatul de lucru), `aprofundare.md` (studiul complet) și `surse.md` (sursele și nota de verificare).

| Domeniu | Despre ce |
|---|---|
| [01-masterminds](01-masterminds/sinteza.md) | doctrinele marilor strategi și procedura „Consiliul” |
| [02-campanii-prezidentiale-sua](02-campanii-prezidentiale-sua/sinteza.md) | campaniile prezidențiale americane 1960–2024 |
| [03-psihologia-persuasiunii](03-psihologia-persuasiunii/sinteza.md) | psihologia persuasiunii și a manipulării (inclusiv apărarea) |
| [04-mesaj-narativ-brand](04-mesaj-narativ-brand/sinteza.md) | mesaj, poveste, brandul candidatului |
| [05-date-sondaje-targetare](05-date-sondaje-targetare/sinteza.md) | date, sondaje, targetare legală |
| [06-digital-social-media](06-digital-social-media/sinteza.md) | digital și rețele sociale |
| [07-teren-gotv-voluntari](07-teren-gotv-voluntari/sinteza.md) | teren, mobilizare, voluntari |
| [08-opozitie-criza-aparare](08-opozitie-criza-aparare/sinteza.md) | adversar, crize, apărare |
| [10-politica-romaneasca-cazuri](10-politica-romaneasca-cazuri/sinteza.md) | cazuri din politica românească |
| [11-campanii-primari-program-local](11-campanii-primari-program-local/sinteza.md) | campanii de primar și program local |
| [12-media-dezbateri-imagine](12-media-dezbateri-imagine/sinteza.md) | media, dezbateri, imagine |
| [13-organizare-buget-finantare](13-organizare-buget-finantare/sinteza.md) | organizare, buget, finanțare |
| [14-industria-datelor-campanii-sua](14-industria-datelor-campanii-sua/sinteza.md) | cum au folosit campaniile americane datele oamenilor |
| [15-campaniile-lui-trump](15-campaniile-lui-trump/sinteza.md) | campaniile Trump 2016, 2020 și 2024 |

Dosarele celor 12 strategi sunt în `masterminds/<nume>/`, fiecare cu `profil-si-doctrina.md`, `carti-metode-tehnici.md`, `aplicare-primar-2028.md` și `surse.md`. Planul general este în [00-plan-maestru-2026-2028.md](00-plan-maestru-2026-2028.md).

## Reguli

- Fiecare tactică e marcată: ✅ legal și etic · ⚠️ legal, dar riscant · ⛔ ilegal în România sau UE, prezentată doar ca să fie recunoscută și combătută.
- Cărțile strategilor au fost studiate prin rezumate, recenzii, extrase și interviuri, nu din textul integral. Citatele sunt scurte și au sursa indicată.
- Fiecare domeniu a fost verificat de un al doilea agent, care a controlat afirmațiile pe surse; corecturile sunt notate în `surse.md`.
- Regulile pentru 2028 (data alegerilor, unul sau două tururi, regulile platformelor) se pot schimba și trebuie reverificate înainte de decizii.

## Public și privat

- **Datele reale ale campaniei** (candidat, localitate, strategie, calendar) nu stau în acest depozit public. Ele stau în `campanie-2028/privat/` (ignorat de git). Agenții citesc întâi acel folder, dacă există, și abia apoi baza generală. Livrabilele cu date interne se salvează în `privat/livrabile/`.
