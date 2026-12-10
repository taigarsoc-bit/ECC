# Sinteză operațională: date, sondaje și targetare pentru campania de primar 2028

Nucleul pe care agentul îl încarcă primul. Detaliile, cifrele și sursele sunt în aprofundare.md și surse.md. Etichete: ✅ legal și etic · ⚠️ legal dar riscant / zonă gri · ⛔ ilegal în România/UE (doar ca informație și pentru apărare). Cercetare la 10 decembrie 2026; legislația se reverifică în forma consolidată din 2028.

## Esența în 10 idei

1. **Datele alocă resurse rare** (orele voluntarilor, banii, timpul candidatului) acolo unde aduc cele mai multe voturi nete. Nu „citesc minți”.
2. **În România, unitatea de targetare este secția de votare** (50–2.000 de alegători arondați, Legea 208/2015, art. 21), coborâtă la stradă și bloc prin delimitarea oficială. Rezultatele și prezența pe secție (pe ore și, la scrutinele recente, pe vârstă și sex) sunt publice și gratuite.
3. **Modelul american nu se poate copia:** în SUA există fișierul public de alegători cu istoric de participare, îmbogățit de brokeri cu date de consum. În UE, profilurile cumpărate și scorurile de opinie politică fără consimțământ sunt ⛔. Cambridge Analytica (până la 87 de milioane de profiluri, FTC: 5 miliarde de dolari pentru Facebook, insolvență în mai 2018) arată costul, iar dovezile arată că psihografia a mutat puțini alegători.
4. **Singurele date individuale curate sunt cele date de oameni, cu consimțământ** (CRM-ul propriu). Opinia politică a unei persoane identificabile este dată cu caracter special: consimțământ explicit, separat.
5. **Partidele (nu independenții) pot primi extrasul din Registrul electoral** (nume, prenume, data nașterii, domiciliu, secție; fără CNP), conform Legii 208/2015, art. 49 alin. 4. GDPR se aplică integral: după scrisorile personalizate trimise de AUR pensionarilor în 2025, AEP a trimis plângerile la ANSPDCP, care a amendat partidul în ianuarie 2026 pentru o cerere de acces, ștergere și opoziție lăsată fără răspuns; în 2025, același partid primise amenzi de 25.000 de euro pentru o aplicație de membri nesecurizată și pentru colectare de date fără temei ⚠️.
6. **Reclamele politice online plătite aproape au dispărut:** Regulamentul (UE) 2024/900 se aplică din 10 octombrie 2025 (targetare doar cu date colectate de la persoană, consimțământ explicit separat, fără date speciale), iar Meta și Google nu mai vând reclame politice în UE. Rămân conținutul organic, canalele proprii cu abonare, site-urile locale conforme și offline-ul.
7. **Contactul personal mută prezența; mesajele impersonale aproape deloc** [dovedit experimental]. Persuasiunea are efecte mici și se stinge (Kalla și Broockman, 49 de experimente): mobilizați baza, persuadați aproape de vot.
8. **Sondajele românești au greșit mult în 2024–2025:** Georgescu 22,94% față de maximum 10,6% în sondajele finale; Simion 40,96% față de 29–34%; în turul doi, două dintre sondajele finale (Sociopol, CURS) au indicat câștigătorul greșit. Lucrați cu scenarii de prezență și cu mai multe surse, nu cu un singur număr.
9. **Victoria se calculează:** numărul de victorie = voturile proiectate ale rivalului + marjă; din deficit rezultă orele de voluntariat necesare. Mobilizarea generală în secțiile adversarului îl ajută pe adversar.
10. **Testați local tot ce contează** (randomizare pe blocuri, A/B pe canalele proprii, experimente în sondaje) și măsurați conversațiile, nu fluturașii.

## Principii și reguli de aur

- **Legalitatea înaintea eficienței.** O sursă de date cu proveniență neclară poate încheia campania (scandal, ANSPDCP, parchet). Fiecare set de date are un temei legal scris.
- **Agregat înaintea individualului.** Ce se poate afla pe secție sau pe bloc nu se colectează pe persoană.
- **Minimizare și termen de ștergere** pentru fiecare câmp colectat.
- **Transparență la fiecare contact:** cine te contactează, de unde are datele, cum te retragi.
- **Nicio alocare fără cifra de randament** (voturi nete pe oră de voluntar, pe secție).
- **Modelul este o ipoteză:** raportul din teren și sondajul pot și trebuie să-l contrazică.
- **Trei scenarii de prezență** (scăzută, medie, ridicată) pentru orice estimare.
- **Datele se construiesc între alegeri**, nu în cele 30 de zile de campanie.
- **Nicio tehnologie nouă în ultima săptămână** (lecția ORCA, Romney 2012).
- **Sondajul intern spune adevărul; sondajul publicat este comunicare.**
- **Campania se încheie sâmbătă la 7:00** (Legea 115/2015, art. 64); mobilizarea finală se planifică până vineri seara.
- **Totul documentat:** registrul de prelucrări, DPIA, dovezile de consimțământ, contractele cu furnizorii.

## Playbook-uri pas cu pas

### P1. Harta secțiilor în 10 zile ✅

1. Construiți tabelul-mamă: cod SIRUTA + număr secție + an.
2. Descărcați rezultatele pe secții de la AEP/BEC pentru locale 2016, 2020, 2024, prezidențiale 2019 și 2025 (ambele tururi), parlamentare și europarlamentare 2024; dacă site-ul oficial nu răspunde, folosiți arhiva Code for Romania.
3. Descărcați prezența pe secții (ore, tip de listă, vârstă, sex) și calculați compoziția votanților pe secție.
4. Obțineți dispoziția primarului privind delimitarea secțiilor și transformați-o în tabel stradă → secție.
5. În QGIS, desenați poligoanele aproximative ale secțiilor pe străzile din OpenStreetMap.
6. Calculați pe secție: prezența, cotele, p − q, volatilitatea, diferența de prezență locale versus prezidențiale, ponderea 65+ și 18–34, tipul de locuire.
7. Segmentați: bază (p − q ≥ +10), swing (|p − q| < 10), adversar (p − q ≤ −10).
8. Produceți trei hărți: cotă, prezență, prioritate. Datele sunt publice și agregate, deci fără GDPR.

### P2. Numărul de victorie și bugetul de ore ✅

1. Votanți estimați pe secție: T = R × t, în trei scenarii de prezență.
2. Voturile proiectate: ale noastre (T × p) și ale rivalului (T × q).
3. Numărul de victorie: W = voturile rivalului + marjă de 2–3% din T; deficit D = W − voturile noastre.
4. Câștigul net la 100 de conversații pe secție: N = 100 × [p × m × (1 − t) + u × a × t + q × b × 2 × t], cu m, a, b calibrați local (ipoteze de pornire: 0,10; 0,05; 0,01).
5. Randamentul pe oră = N / 100 × conversații pe oră (blocuri circa 8, case 6, sat 4, de calibrat).
6. Umpleți secțiile în ordinea randamentului, până la plafon (o conversație la doi alegători pe trecere); păstrați 10–15% rezervă.
7. Comparați câștigul total cu D. Exemplul din aprofundare (6 secții, 9.000 de alegători): proiecția arată o pierdere la 147 de voturi; cu marja de siguranță, W ≈ 1.770 și D ≈ 250; 360 de ore aduc circa 93 de voturi nete, deci campania are nevoie de aproape trei ori mai multe ore sau de alte pârghii.
8. Recalculați săptămânal cu datele din teren.

### P3. CRM conform GDPR de la zero ✅

1. Stabiliți operatorul (partid, filiala, candidatul independent) și acordul între operatori asociați, dacă e cazul.
2. Alegeți instrumentul (CiviCRM pe server în UE, Qomon, Ecanvasser, NationBuilder, foaie criptată în comune) și semnați contractul de prelucrare.
3. Scrieți nota de informare, formularul cu bife separate (contact; opinie politică) și politica de păstrare (de exemplu, ștergere la 6 luni după alegeri fără reconfirmare).
4. Completați registrul de prelucrări și o DPIA; numiți DPO dacă prelucrați la scară largă date speciale.
5. Configurați accesul pe roluri, autentificarea în doi pași, jurnalul de acces, interdicția exporturilor pe telefoane personale.
6. Instruiți voluntarii: ce notează, ce nu notează, cum cer consimțământul.
7. Stabiliți procedura pentru cereri de acces sau ștergere (răspuns în cel mult o lună) și pentru incidente (72 de ore către ANSPDCP).

### P4. Teren: fișe agregate plus identificare consimțită ✅

1. Fiecare voluntar are o zonă (bloc sau stradă) din secțiile prioritare.
2. La fiecare ușă: conversația scurtă; la final, fișa agregată (uși, conversații, susținători, nehotărâți, adversari, teme), fără nume.
3. Dacă persoana vrea să rămână în contact: date de contact cu consimțământ; separat, doar cu consimțământ explicit, nivelul de susținere 1–5 și intenția de vot.
4. Seara: import în CRM, deduplicare, verificarea consimțămintelor.
5. Săptămânal: listele de mobilizare (susținere ≥ 4, intenție nesigură), de persuasiune (susținere 3) și de voluntari (susținere 5 și implicare).
6. Ultimele 10 zile: a doua trecere doar la susținătorii identificați, cu plan de vot (când, unde, cu cine merg).

### P5. Sondajul de referință și sondajele de etapă ✅

1. Caiet de sarcini identic pentru trei institute: populația (alegătorii din UAT), n și marja, modul (față în față în comune, mixt în orașe), durata, ponderarea pe structura votanților de la ultimele locale, livrabilele (date brute, tabele, raport, chestionar), confidențialitatea, regimul GDPR.
2. Conținutul: notorietate, imagine, teme (MaxDiff), intenție de vot cu filtru de alegători probabili, profilul nehotărâților, experimente de mesaj pe variante aleatorii.
3. Citirea: marja pentru diferența dintre doi candidați este aproape dublă; subgrupurile au marje mari; prezentați trei scenarii de prezență.
4. Brushfire la mijlocul pre-campaniei; tracking doar în municipii mari, sectoare și București.
5. La publicare: institutul, perioada și metodologia, eșantionul și marja, cine a comandat și cine a plătit (Legea 115/2015, art. 73); nicio prezentare în ultimele 48 de ore (art. 74).

### P6. Extrasul din Registrul electoral (doar pentru partide) ⚠️

1. Cerere scrisă către primar, pe cheltuiala partidului; primarul predă extrasul în cel mult 24 de ore de la cerere și cel târziu cu 10 zile înaintea alegerilor (Legea 208/2015, art. 49 alin. 4; pentru locale, verificați și Legea 115/2015, art. 17 alin. 2, în forma din 2028).
2. Scop documentat: comunicare electorală prin poștă pentru scrutinul respectiv; inclus în registru și în DPIA.
3. Folosiți doar numele și adresa; data nașterii numai pentru o selecție justificată și transparentă.
4. Informarea de la art. 14 GDPR tipărită în fiecare scrisoare: operator, sursa, scopul, termenul de ștergere, drepturile, contactul DPO.
5. Fără combinare cu alte surse pentru deducerea opiniilor ⛔; fără transmitere decât către tipografie și poștă, cu contract.
6. Varianta minimă: calculați agregate pe secție (alegători pe grupe de vârstă), apoi ștergeți datele personale.
7. Ștergere după alegeri, cu proces-verbal; păstrați doar lista de suprimare.

### P7. Comunicarea digitală după TTPA

1. ✅ Conținut organic zilnic pe paginile proprii; voluntarii distribuie din conturile lor reale, din convingere.
2. ✅ Construiți canalele proprii: newsletter, canal WhatsApp sau Telegram, SMS, toate cu înscriere voluntară; testați A/B subiectul și apelul la acțiune.
3. ✅ Reclame pe site-uri de știri locale care acceptă publicitate politică și aplică TTPA: etichetă, notă de transparență, încărcare în repozitoriul european; plasare contextuală (secțiunea locală), fără date personale.
4. ⚠️ Geotargetarea după IP sau locație, influencerii locali plătiți și declarați: risc juridic și de eliminare de pe platforme; doar cu avizul juristului.
5. ⛔ Influenceri plătiți nedeclarați, conturi false, boți, reclame neetichetate, deepfake.

### P8. Mobilizarea finală în ultimele 10 zile ✅

1. Lista: susținătorii identificați cu consimțământ, cu intenție nesigură, în ordinea secțiilor cu randament mare.
2. Contact personal (vizită sau apel de voluntar), cu întrebarea despre planul de vot: când, de unde pleacă, cu cine merge [dovedit experimental].
3. Mesaje de normă socială agregată („la ultimele locale, în cartierul tău a votat X%”), niciodată informații despre participarea unor persoane anume.
4. Ultimele contacte până vineri seara; campania se încheie sâmbătă la 7:00; duminică nicio propagandă.
5. Ziua votului: observatori și delegați instruiți, monitorizarea prezenței oficiale pe ore pentru detectarea anomaliilor.

### P9. Apărarea împotriva tehnicilor întunecate ✅

1. Tabloul de anomalii pe secții: prezență peste 85–90%, urnă mobilă mult peste medie, peste 10% mai mulți înscriși decât la scrutinul trecut, salturi ale listelor suplimentare.
2. Monitorizarea repozitoriului european de reclame politice și a conturilor noi coordonate.
3. Dosar de probe (capturi datate, martori) pentru: date folosite ilegal (cerere art. 15 GDPR, plângere ANSPDCP), sondaje false sau push poll (CNA, BEC), conturi false și influenceri nedeclarați (platforma, ANCOM, AEP), cumpărarea voturilor (poliție, parchet).
4. Răspuns public rapid, cu fapte și cu materialul original, pregătit dinainte pentru deepfake.

### Ce nu se face niciodată ⛔

- Cumpărarea sau „împrumutarea” de baze de date cu alegători, telefoane sau emailuri.
- Extragerea datelor de pe rețele sociale pentru profiluri politice.
- Folosirea în campanie a copiilor listelor suplimentare obținute ca observator.
- Push poll, sondaje false, mesaje de demobilizare țintită.
- Conturi false, boți, astroturfing, influenceri nedeclarați, deepfake.
- Cadouri electorale, transport organizat cu beneficii, intimidare, manipularea listelor sau a urnei mobile.

## Checklist-uri

### Înainte de primul contact cu alegătorii

- [ ] Operator stabilit, contracte de prelucrare semnate cu toți furnizorii.
- [ ] Notă de informare, formular cu bife separate, politică de păstrare.
- [ ] Registru de prelucrări, DPIA, DPO (dacă e cazul).
- [ ] Acces pe roluri, autentificare în doi pași, jurnal de acces.
- [ ] Voluntari instruiți: ce notează, ce nu notează.
- [ ] Procedură pentru cereri de acces sau ștergere și pentru incidente.

### Comandarea și citirea unui sondaj

- [ ] Trei oferte pe același caiet de sarcini.
- [ ] Mod potrivit localității; ponderare pe structura votanților reali.
- [ ] Filtru de alegători probabili calibrat pe prezența reală.
- [ ] Date brute, tabele, chestionar și raport metodologic livrate.
- [ ] Marjele pentru diferențe și subgrupuri calculate înainte de concluzii.
- [ ] Trei scenarii de prezență.

### Ritmul săptămânal

- [ ] Luni: import, deduplicare, verificarea consimțămintelor, tablou de bord actualizat.
- [ ] Marți: realocarea orelor după randament; alegerea testului săptămânii.
- [ ] KPI: ore, uși, conversații pe oră, consimțăminte, voluntari, abonați, voturi nete estimate pe secție.
- [ ] Un test A/B sau un experiment pe blocuri în desfășurare.

### Furnizor de date sau tehnologie

- [ ] De unde provin datele și pe ce temei legal? Dovezi scrise.
- [ ] Unde sunt găzduite datele? Transferuri în afara UE și garanțiile lor.
- [ ] Contract de prelucrare, ștergere la final, audit.
- [ ] Fără promisiuni de „profiluri psihologice” sau „baze cu toți alegătorii”.

### Ultima săptămână și ziua votului

- [ ] Lista de mobilizare finală pregătită, cu plan de vot pentru fiecare susținător.
- [ ] Ultimele contacte încheiate până vineri seara.
- [ ] Observatori și delegați acreditați și instruiți, cu fișe de incidente.
- [ ] Tabloul de anomalii pregătit pe datele de prezență pe ore.
- [ ] Plan de ștergere a datelor după alegeri.

## Greșeli fatale

1. Cumpărarea unei „baze de date cu alegători” sau a unor liste de telefoane: risc de amendă, de dosar și de scandal care schimbă subiectul campaniei.
2. Notarea opiniei politice lângă un nume fără consimțământ explicit.
3. Mobilizarea generală în secțiile adversarului (randament net negativ).
4. Încrederea într-un singur sondaj sau în sondajele publicate de alții (România 2024 și 2025).
5. Ignorarea unei posibile creșteri bruște a prezenței (turul doi din 2025: de la 53,21% la 64,72%).
6. Grupuri WhatsApp în care oamenii sunt adăugați fără acord.
7. Folosirea în campanie a listelor suplimentare fotografiate ca observator.
8. Influenceri plătiți nedeclarați sau reclame neetichetate (cazul prezidențialelor anulate din 2024).
9. O aplicație nouă, netestată, în ultima săptămână sau în ziua votului.
10. Mesaje partizane după sâmbătă la 7:00.
11. Fluturași numărați ca „contacte”: efort mare, efect apropiat de zero.
12. Datele păstrate la nesfârșit după alegeri.
13. Aplicații și formulare nesecurizate sau cereri de acces și ștergere ignorate: în 2025–2026, ANSPDCP a amendat AUR pentru o aplicație de membri care expunea CNP-uri și date despre religie, pentru colectare fără temei și pentru o cerere fără răspuns.

## Cum aplic la o campanie de primar în România 2028

**Cadrul legal de pornire:** primarul se alege într-un singur tur, cu majoritate relativă (Legea 115/2015, art. 101); în 2025–2026 au fost depuse proiecte pentru două tururi, neadoptate la data cercetării. Dacă se schimbă legea, numărul de victorie în turul doi devine 50% din voturile valabile + 1. Campania durează 30 de zile și se încheie sâmbătă la 7:00.

**Calendar de lucru (T = ziua votului):**

- **T − 18 până la T − 12 luni:** harta secțiilor (P1), CRM și conformitate (P3), colectare consimțită între alegeri (petiții locale, evenimente, voluntariat).
- **T − 12 până la T − 9 luni:** sondajul de referință și 2–4 focus grupuri (P5).
- **T − 9 până la T − 3 luni:** teren de identificare (P4), recrutarea voluntarilor, primele experimente pe blocuri și pe canalele proprii.
- **T − 3 până la T − 1 lună:** sondaj de etapă, realocare, persuasiune.
- **Campania (30 de zile):** persuasiune în secțiile swing, materiale conforme TTPA și cerințelor AEP, extrasul din Registrul electoral pentru partide (P6, ⚠️).
- **Ultimele 10 zile:** mobilizarea susținătorilor identificați (P8).
- **După vot:** analiza pe secții, ștergerea datelor, lecții pentru 2032.

**Note de scară:**

- **Comună** (de regulă câteva mii de alegători și puține secții; comunele periurbane foarte mari se tratează ca orașe): prezența în rural a fost circa 59% la localele din 2024, mult peste cea urbană. Candidatul și voluntarii pot vizita aproape toate gospodăriile; foaie de calcul criptată și fișe agregate sunt suficiente. Un sondaj față în față de 300–400 de interviuri doar dacă bugetul permite; altfel, conversațiile structurate din teren. Marjele de victorie pot fi de câteva zeci de voturi: fiecare susținător identificat contează. Atenție specială la urna mobilă și la înscrierile bruște prin viză de reședință.
- **Oraș** (de regulă de la câteva mii la câteva zeci de mii de alegători): targetarea pe secții devine decisivă; sondaj mixt de 400–600 de interviuri; CRM simplu; site-uri și pagini locale; experimente pe blocuri.
- **Municipiu** (de regulă de la circa 10.000 la peste 250.000 de alegători): stiva completă, dimensionată după mărime: benchmark de 600–800, brushfire, hărți QGIS, CRM dedicat, analist de date, teste A/B, experimente randomizate pe blocuri.
- **Sector al Bucureștiului** (sute de mii de alegători): prezența urbană scăzută (43% în urban la localele din 2024) face mobilizarea centrală; blocuri dense înseamnă multe conversații pe oră; MRP pe secții devine posibil; tracking în ultimele săptămâni.
- **Primăria Generală a Capitalei** (1.807.213 alegători înscriși la parțialele din decembrie 2025, prezență 32,64%, câștigător cu 211.562 de voturi, adică 36,16%): echipă de date profesionistă, MRP pe secții și sectoare, tracking, coordonare între sectoare, mobilizare diferențiată pe sectoare. La o prezență de o treime, baza mobilizată decide.

## Reguli de decizie pentru agent

- **Dacă** candidatul propune cumpărarea sau primirea unei liste de alegători, telefoane sau emailuri → refuză, explică riscul ⛔ și oferă alternativa: CRM consimțit plus harta secțiilor.
- **Dacă** candidatul este independent → nu recomanda extrasul din Registrul electoral (nu are dreptul); construiește totul pe consimțământ și pe date agregate.
- **Dacă** candidatul este de partid și vrea scrisori nominale → aplică P6, cu informare art. 14, minimizare și ștergere; semnalează riscul ⚠️ și cazul AUR din 2025–2026.
- **Dacă** un alegător cere acces, ștergere sau oprirea contactului → răspuns în cel mult o lună, trecere pe lista de suprimare și dovadă scrisă a răspunsului; o cerere ignorată poate aduce amendă și o știre negativă.
- **Dacă** o secție are p − q ≤ −10 → fără mobilizare generală acolo; doar susținătorii identificați.
- **Dacă** o secție are p − q ≥ +10 și prezență sub media localității → prioritate maximă de mobilizare.
- **Dacă** avansul într-un sondaj este mai mic decât dublul marjei de eroare → tratează cursa ca nedecisă.
- **Dacă** sondajele publicate se contrazic → cere datele brute și metodologia, compară modurile de culegere și construiește trei scenarii de prezență.
- **Dacă** un sondaj publicat nu indică institutul, metodologia, eșantionul, marja și plătitorul → tratează-l ca propagandă și verifică încălcarea art. 73 din Legea 115/2015.
- **Dacă** deficitul D depășește câștigul estimat din orele disponibile → recrutare de voluntari, a doua trecere de mobilizare, alte pârghii; nu umfla ipotezele de efect.
- **Dacă** cineva propune un mesaj care descurajează votul unui grup → refuză ⛔ și propune mobilizarea propriei baze.
- **Dacă** apare un mesaj care arată că adversarul folosește date ilegale → dosar de probe, plângere ANSPDCP, comunicare publică factuală.
- **Dacă** se cere promovare plătită pe Facebook, Instagram sau Google → explică faptul că nu mai acceptă reclame politice în UE din octombrie 2025; propune site-uri locale conforme TTPA, canale proprii și offline.
- **Dacă** se cere targetarea unei liste încărcate într-o platformă → doar cu date colectate direct de la persoane și cu consimțământ explicit separat pentru publicitate politică (art. 18 TTPA); altfel, nu.
- **Dacă** voluntarii vor să noteze ce votează vecinii sau rudele cuiva → interzis; doar fișe agregate.
- **Dacă** se apropie sâmbăta dinaintea votului → toate contactele finale programate până vineri seara.
- **Dacă** există mai puțin de 20 de unități (blocuri, străzi) pe variantă → nu promite rezultate statistice dintr-un experiment; folosește-l doar ca indiciu.
- **Dacă** se cere un CRM rapid → instrument cu găzduire în UE, contract de prelucrare, roluri, autentificare în doi pași; altfel, foaie criptată pentru comune.
- **Dacă** legea schimbă sistemul la două tururi → recalculează numărul de victorie pentru ambele tururi și planifică mobilizarea de două ori.
- **Dacă** o anomalie apare în datele de prezență pe ore din ziua votului → anunță observatorii și juristul, documentează, contestă în termen; nu face acuzații publice fără probe.
- **Dacă** informația legală provine din 2015–2025 → recomandă reverificarea formei consolidate din 2028 înainte de aplicare.

## Întrebări pe care agentul trebuie să le pună candidatului

1. În ce UAT candidați (comună, oraș, municipiu, sector, București) și câți alegători sunt înscriși?
2. Candidați din partea unui partid sau ca independent? Cine va fi operatorul de date?
3. Ce date aveți deja (liste de membri, voluntari, abonați, petiții)? Cum au fost colectate și cu ce consimțământ?
4. Ați candidat sau a candidat partidul în 2020 și 2024 în această localitate? Cu ce rezultate pe secții?
5. Cine este principalul rival și unde este puternic?
6. Câți voluntari activi puteți avea și câte ore pe săptămână?
7. Ce buget aveți pentru cercetare (sondaje, focus grupuri) și pentru tehnologie?
8. Aveți un responsabil cu protecția datelor sau un jurist pentru campanie?
9. Ce canale proprii aveți (pagini, newsletter, grupuri) și câți urmăritori reali, din localitate?
10. Ce teme locale credeți că decid votul și pe ce vă bazați?
11. Ce informații aveți despre prezența la vot pe cartiere sau sate?
12. Există în localitate istoric de anomalii (urnă mobilă, liste suplimentare, înscrieri bruște)?
13. Ce furnizori v-au oferit „baze de date” sau „targetare” și ce au promis?
14. Sunteți dispus să testați mesaje și tactici, chiar dacă rezultatul vă contrazice intuiția?
15. Cine decide alocarea voluntarilor și cât de repede se pot schimba deciziile?
16. Ce observatori și delegați puteți acoperi în ziua votului?
17. Ce politică de păstrare a datelor acceptați după alegeri?
18. Cum reacționați dacă un adversar folosește date ilegale sau conținut fals împotriva voastră?
