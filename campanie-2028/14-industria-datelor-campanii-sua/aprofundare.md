# Industria datelor din spatele campaniilor americane: brokeri, firme de targetare, psihografie și ce înseamnă pentru un primar în 2028

**Pentru cine:** agentul de date („Messina”) și agentul digital („Parscale”) ai echipei de campanie. **Data documentului:** 10 decembrie 2026. **Ce acoperă:** cum au fost obținute, combinate și folosite datele oamenilor în campaniile americane (firmă cu firmă, tehnică cu tehnică, scandal cu scandal), ce spune știința despre efectul real, ce s-a întâmplat juridic și ce se poate face legal în România la alegerile locale din 2028.

**Cum citiți etichetele:** ✅ legal și etic · ⚠️ legal, dar riscant sau zonă gri (motivul este explicat) · ⛔ ilegal în România/UE (descris doar ca informație, pentru recunoaștere și apărare). Tehnicile ⛔ sunt descrise la nivelul de detaliu din presă, mărturii și literatura academică, fără instrucțiuni de execuție.

**Cum citiți sursele:** legăturile sunt în text și în `surse.md`; ce nu am putut verifica în această sesiune este marcat „[nereverificat]”. Dosarul vecin `05-date-sondaje-targetare` acoperă istoria campaniilor Obama, Romney și Clinton, sondajele și stiva legală românească; aici mă concentrez pe industria datelor.

## 1. Ideea centrală

1. **Mașina americană are cinci piese:** (a) fișierul public de alegători (cine este înscris, unde locuiește, uneori partidul și la ce alegeri a votat); (b) date comerciale atașate de brokeri; (c) modele statistice care dau fiecărui alegător scoruri; (d) instrumentele de potrivire ale platformelor (Facebook, Google, televiziunea conectată), care transformă o listă de nume în public pentru reclame; (e) testarea în masă a mesajelor.
2. **Datele nu citesc minți.** Cel mai solid rezultat al cercetării este că efectele persuasive ale contactului de campanie și ale reclamelor sunt mici în alegerile generale ([Kalla și Broockman, 2018](https://www.cambridge.org/core/journals/american-political-science-review/article/minimal-persuasive-effects-of-campaign-contact-in-general-elections-evidence-from-49-field-experiments/753665A313C4AB433DBF7110299B7433); [Coppock, Hill și Vavreck, 2020](https://isps.yale.edu/sites/default/files/publication/2021/02/smalleffect_eabc4046.full_.pdf)). Datele contează cel mai mult pentru **alocarea resurselor**, **mobilizare**, **strângere de fonduri** și **testare**.
3. **Mare parte din „magia” psihografică a fost marketing.** Autoritatea britanică pentru protecția datelor (ICO) a conchis în 2020 că metodele SCL/Cambridge Analytica erau „în principal procese bine cunoscute, folosind tehnologie disponibilă comun”, iar acuratețea reală a predicțiilor pe oameni noi era „probabil mult mai mică” ([scrisoarea ICO din 2 octombrie 2020](https://cy.ico.org.uk/media2/migrated/2618383/20201002_ico-o-ed-l-rtl-0181_to-julian-knight-mp.pdf)).
4. **Efectele mici contează totuși în curse strânse.** Un câștig de 1–2 puncte procentuale, obținut prin testare și mobilizare, poate decide o primărie câștigată la câteva sute de voturi.
5. **În SUA aproape totul este legal pentru campanii**, pentru că nu există o lege federală generală a datelor personale, iar organizațiile politice sunt exceptate de la multe legi statale. **În UE, aproape tot lanțul american este interzis** fără consimțământ: opiniile politice, inclusiv cele deduse, sunt date speciale (art. 9 GDPR), iar din 10 octombrie 2025 Regulamentul (UE) 2024/900 (TTPA) limitează drastic targetarea politică online.
6. **Pentru România 2028 rămâne un echivalent legal puternic:** date publice agregate pe secții de votare, date de recensământ, CRM (bază de date cu susținători) construit pe consimțământ, testarea conținutului organic și experimente de teren. Detaliile sunt în secțiunea 7.

## 2. Materia primă: de unde vin datele

### 2.1 Fișierul de alegători (voter file)

În SUA, fiecare stat ține lista oficială a alegătorilor înscriși și o vinde sau o dă campaniilor, partidelor și, uneori, oricui. Comisia federală de asistență electorală (EAC) a sintetizat, pe baza datelor NCSL, regimul fiecărui stat ([EAC, „Availability of Voter File Information”](https://www.eac.gov/sites/default/files/voters/Available_Voter_File_Information.pdf)):

- **Prețul fișierului statal** variază de la 0 la 37.000 de dolari: Alabama 37.000, California 15.000, Wisconsin 12.500, Louisiana 5.000; Florida, Carolina de Nord, Ohio, Indiana, Oklahoma, Washington și Vermont îl dau gratuit.
- **Accesul** este „deschis”, „mixt” (doar anumite categorii de solicitanți) sau „restricționat” (de exemplu Illinois, Maryland, Minnesota, Dakota de Nord).
- **Utilizarea:** EAC notează că „chiar și cele mai puțin restrictive state interzic folosirea comercială” a fișierului; folosirea politică este însă liberă.
- **Conținutul tipic:** nume, adresă de domiciliu și de corespondență, an sau dată de naștere, uneori telefon, data înscrierii, **partidul declarat** (în statele cu înscriere partizană) și **istoricul de participare** (la ce alegeri a votat persoana, nu cu cine). Colorado, de pildă, livrează nume complet, adresă, anul nașterii, partid și istoric de vot.
- **Ce rămâne confidențial:** de regulă numărul de asigurare socială (SSN), numărul permisului de conducere, data completă a nașterii și semnătura.

**De ce contează istoricul de vot:** din el se calculează „propensiunea” (probabilitatea de a vota). Un om care a votat la 4 din ultimele 4 alegeri și unul care a votat la 0 din 4 primesc tratamente complet diferite. Politologul Eitan Hersh a arătat în *Hacking the Electorate: How Campaigns Perceive Voters* (Cambridge University Press, 2015) că ceea ce campaniile „știu” despre alegători vine în principal dintr-un nucleu de **registre publice**, a căror bogăție diferă de la stat la stat, iar această variație explică diferențe de strategie între state ([pagina cărții la Cambridge University Press](https://www.cambridge.org/core/books/hacking-the-electorate/C0D269F47449B042767A51EC512DD82E)). Datele comerciale au, în analiza lui, putere predictivă comparativ limitată [rezumat din descrieri și recenzii; cartea nu a fost citită integral].

**Echivalentul românesc:** nu există. În România nu este public cine a votat; partidele pot primi extrase din Registrul electoral (nume, prenume, data nașterii, domiciliu, secția) numai în condițiile legii, fără istoric de vot (detalii și limite în dosarul 05, secțiunea 6.5).

### 2.2 Datele comerciale atașate (append) și brokerii

Fișierul de alegători este „îmbogățit” (enhancement) prin potrivire cu baze de date de consum, pe nume, adresă și dată de naștere. Categoriile raportate în industrie:

- achiziții și programe de fidelitate („cumpără gospodăria mai multă carne decât legume?” era un exemplu dat de TIME despre i360);
- abonamente la reviste, donații către cauze, cumpărături online și prin catalog;
- proprietatea asupra casei și valoarea ei, mașina deținută, venitul estimat, numărul de copii, animalele de companie;
- licențe de vânătoare și pescuit, care în unele state sunt registre publice [raportat frecvent în literatura de specialitate; nereverificat într-o sursă primară în această sesiune];
- religia „modelată” (estimată statistic) și etnia „modelată”, prezente în fișierele expuse de Deep Root în 2017 (secțiunea 6.1).

**Cât de multe date:** în 2016, Michael Palmer, președintele i360, spunea revistei TIME că firma are „sute, dacă nu mii de informații” despre fiecare american, colectate din arhive ale tribunalelor, de la dealeri auto și din programe de fidelitate ([TIME, 31 iulie 2016](https://time.com/4432432/koch-brothers-voter-data/)). Tot el: datele nu sunt „totul” într-o campanie (în original: „Data isn't the end all, be all of a campaign”). În materialele analizate de The Markup, i360 pretindea „1.800 de date unice despre toți cei 270 de milioane de americani” ([The Markup, 8 noiembrie 2022](https://themarkup.org/privacy/2022/11/08/how-political-campaigns-use-your-phones-location-to-target-you)).

**Ce a găsit ICO în serverele SCL/Cambridge Analytica** (inventar din septembrie 2015, sursă primară):

- fișiere naționale de alegători de la L2 („Labels & Lists”) și Data Trust: circa 50 de date pentru 160 de milioane de persoane;
- date de consum de la Acxiom și Infogroup: circa 500 de date pentru 160 de milioane de persoane;
- date de consum de la Data Trust: 3.000 de date pentru 100 de milioane de persoane;
- rezultate electorale de la Magellan, „inventare psihografice” (10 date pentru 30 de milioane de persoane), un graf Facebook cu 30 de milioane de persoane și 570 de „like”-uri per persoană, 80.000 de sondaje republicane, date ale membrilor ForAmerica (14,6 milioane de comentarii, 240 de milioane de aprecieri), adrese de email de la Infogroup (30 de milioane) și Data Trust (26 de milioane);
- SCL cumpăra date comerciale în volum mare („după o estimare, peste 130 de miliarde de date”), iar unele seturi semănau cu date americane de alegători scurse anterior online ([ICO, 2020](https://cy.ico.org.uk/media2/migrated/2618383/20201002_ico-o-ed-l-rtl-0181_to-julian-knight-mp.pdf)).

**Brokerii mari și cine îi deține azi:**

| Broker | Ce vinde | Proprietar și evenimente verificate |
| --- | --- | --- |
| Acxiom | profile de consum, segmente de marketing, rezolvarea identității | divizia de marketing vândută către IPG pentru 2,3 miliarde de dolari (anunț 2 iulie 2018); IPG a fost preluată de Omnicom la 26 noiembrie 2025; Acxiom a declarat că licențierea politică este „sub 1%” din afaceri |
| LiveRamp | „graful de identitate”, potrivirea listelor cu platformele, camere curate de date | rămasă din vechiul Acxiom în 2018; Publicis a anunțat la 17 mai 2026 cumpărarea ei pentru circa 2,2 miliarde de dolari (finalizare estimată la sfârșitul lui 2026) |
| Epsilon | date de consum și marketing direct | cumpărată de Publicis în 2019 pentru 4,4 miliarde de dolari |
| Experian, Equifax | date de credit și de marketing | birouri de credit cu divizii de marketing; Experian apare în datele recuperate de ICO de la SCL |
| Oracle Data Cloud (Datalogix, BlueKai) | date de cumpărături și cookie-uri | Oracle a ieșit din publicitate în 2024; un proces colectiv privind confidențialitatea închis în 2024 printr-un acord de 115 milioane de dolari |
| Infutor, Nielsen | identitate și consum (Infutor); audiențe TV (Nielsen) | detalii corporative nereverificate în această sesiune |

Surse: [Axios despre Acxiom](https://www.axios.com/2018/07/02/interpublic-mediabrands-buys-majority-of-axciom-for-23-billion-dollars-1530570665), [Axios despre Omnicom–IPG](https://www.axios.com/2025/11/26/omnicom-ipg-deal), [Adweek despre Publicis–LiveRamp](https://www.adweek.com/agencies/publicis-to-acquire-liveramp-for-22-billion/), [Marketing Dive despre ieșirea Oracle](https://www.marketingdive.com/news/oracle-exits-advertising-business-revenue-falloff/718832/), [The Register despre acordul Oracle](https://www.theregister.com/2024/07/22/oracle_settles_privacy_case/).

**Cât plătesc campaniile:** potrivit unei analize OpenSecrets citate de EFF, grupurile politice au plătit cel puțin 23 de milioane de dolari către 37 de brokeri de date în ciclul 2020 ([EFF, aprilie 2024](https://www.eff.org/deeplinks/2024/04/how-political-campaigns-use-your-data-target-you)).

### 2.3 Date comportamentale online: cookie-uri, ID-uri de dispozitiv, locație, SDK-uri

**Mecanismul.** Telefoanele au un identificator publicitar (MAID). Aplicații banale (vreme, jocuri, navigație) includ biblioteci de cod (SDK) care trimit locația GPS către agregatori; în plus, licitațiile în timp real pentru reclame (RTB) transmit date despre dispozitiv. Brokeri de locație precum Near Intelligence, Gravy Analytics, Mobilewalla, X-Mode sau Kochava cumpără și revând aceste fluxuri.

**Cazuri politice documentate:**

- **Biserici (CatholicVote, 2018–2021):** organizația a folosit locația telefoanelor pentru a identifica oameni care mergeau frecvent la biserici catolice. În Missouri, 2018, i-a țintit cu reclame care îl numeau pe candidatul democrat la Senat „anti-catolic” (The Markup). Pentru 2020, organizația ar fi anunțat că a identificat circa 200.000 de catolici din Wisconsin care au fost la slujbă de cel puțin trei ori în 90 de zile, iar președintele ei, Brian Burch, ar fi spus că este „doar un client” al bursei de reclame, alături de mii de alți marketeri ([National Catholic Reporter](https://www.ncronline.org/news/parish/pro-trump-group-targets-catholic-voters-using-cell-phone-technology)) [nereverificat: pagina nu a putut fi deschisă]. Criticii au subliniat că parohiile nu știau și nu consimțiseră.
- **Secțiile de votare (DSPolitical, „Last Word”):** produs care viza oamenii aflați la coadă la vot, descris de cofondatorul Jim Walsh drept „o audiență captivă”; firma spune că nu l-a mai oferit după 2018 ([The Markup](https://themarkup.org/privacy/2022/11/08/how-political-campaigns-use-your-phones-location-to-target-you)).
- **Clinici (Near Intelligence și Veritas Society):** senatorul Ron Wyden a dezvăluit în februarie 2024 că o organizație anti-avort din Wisconsin (The Veritas Society), printr-o agenție de publicitate, a folosit datele Near pentru a ținti cu reclame vizitatorii a 600 de clinici Planned Parenthood din 48 de state ([comunicatul senatorului Wyden](https://www.wyden.senate.gov/news/press-releases/wyden-reveals-phone-data-used-to-target-abortion-misinformation-at-visitors-to-hundreds-of-reproductive-health-clinics)).
- **Clădiri oficiale și mitinguri (Phunware):** potrivit The Markup, firma ar fi „geofence”-uit (a trasat un perimetru virtual în jurul) reședinței guvernatorului Georgiei în 2018, pentru clienți din domeniul sănătății care voiau să ajungă la legiuitori; operatori de acest tip au vizat, în general, și participanții la mitinguri, dar colectarea ID-urilor de dispozitiv la mitingurile Trump din 2020 nu este confirmată documentar [nereverificat] ([The Markup](https://themarkup.org/privacy/2022/11/08/how-political-campaigns-use-your-phones-location-to-target-you); [The Intercept, 11 decembrie 2019](https://theintercept.com/2019/12/11/the-donald-trump-campaign-is-deploying-phone-location-tracking-technology/)).
- **Segmente partizane din locație:** Gravy Analytics vindea audiențe „Likely Republican Voter” și „Likely Democrat Voter”; parteneriatul anunțat în 2019 între Kochava și TargetSmart s-a încheiat după ce FTC a dat în judecată Kochava în 2022 (The Markup).

**Reacția autorităților americane:** Comisia Federală pentru Comerț (FTC) a acționat împotriva X-Mode (ianuarie 2024), apoi împotriva Gravy Analytics/Venntel și Mobilewalla (3 decembrie 2024), reproșând, între altele, vânzarea unor caracteristici sensibile deduse din locație, precum „activitățile politice și convingerile religioase”; ordinele finale au fost emise la 14 ianuarie 2025 ([FTC, decembrie 2024](https://www.ftc.gov/news-events/news/press-releases/2024/12/ftc-takes-action-against-gravy-analytics-venntel-unlawfully-selling-location-data-tracking-consumers)).

**Targetarea după IP (IP targeting):** firme precum El Toro (Louisville, Kentucky) potrivesc adresele din fișierul de alegători cu adresele IP ale gospodăriilor și livrează reclame pe toate dispozitivele din casă. El Toro pretindea că a fost folosită în peste 4.000 de campanii politice, cu potrivire „la un nivel de încredere de 95%”, și că servea reclame „de până la 3 ori pe zi per gospodărie” (EFF, The Markup). Carolyn Rush, candidată democrată în districtul 2 din New Jersey, care a plătit 12.800 de dolari pentru acest serviciu în 2022, a spus că a făcut „nu prea mult” pentru campania ei. Cifrele de eficiență sunt declarate de vânzător, nu măsurate independent.

**În România:** toate acestea sunt ⛔ pentru o campanie fără consimțământ explicit, separat, pentru publicitate politică (art. 18 TTPA) și fără temei pentru date speciale (art. 9 GDPR). Le recunoașteți ca să le puteți documenta și raporta dacă le folosește un adversar.

### 2.4 Datele din platformele sociale

**Custom Audiences și Lookalike (Facebook, din 2012, respectiv 2013).** Campania încarcă o listă (emailuri, telefoane, nume și adrese), platforma o potrivește cu conturile proprii după ce datele sunt transformate criptografic (hash), apoi afișează reclame exact acelor oameni. „Lookalike” extinde publicul la oameni care seamănă statistic cu lista inițială. Cercetările au arătat că publicurile asemănătoare moștenesc distorsiunile demografice și politice ale listei de pornire ([Privacy International despre analiza Wired](https://privacyinternational.org/examples/1973/emerging-analysis-explains-how-trump-campaign-used-facebooks-tools-target-users)). Google are un echivalent (Customer Match).

**Datele prietenilor (2010–2015).** Interfața de programare a Facebook permitea aplicațiilor să citească date și despre prietenii utilizatorului. Două campanii au exploatat-o în moduri foarte diferite:

- **Obama 2012, „targeted sharing”:** circa un milion de susținători au dat aplicației campaniei acces la datele lor Facebook; aplicația căuta în listele lor de prieteni oameni pe care campania voia să-i convingă, iar susținătorul era rugat să le trimită personal un mesaj. Carol Davidsen, fostă directoare de integrare a datelor și analiză media, a scris pe Twitter în 2018 că Facebook le-a permis accesul „pentru că erau de partea noastră” și că proiectul a fost singurul care „a părut înfiorător, deși am respectat regulile”. Rayid Ghani, fost șef al echipei științifice, a replicat că nu au obținut datele de contact ale prietenilor și nu i-au contactat direct ([AP, prin KOMO, 21 martie 2018](https://komonews.com/news/nation-world/obama-campaign-advisers-say-they-used-facebook-data-properly-03-21-2018)).
- **Kogan/GSR, 2014:** aplicația-chestionar „thisisyourdigitallife” a colectat date de la circa 300.000 de utilizatori plătiți și de la prietenii lor (estimarea Facebook: până la 87 de milioane de persoane), iar datele derivate au fost vândute către SCL (secțiunea 3.4).

**Restricțiile ulterioare ale platformelor:** Facebook a anunțat în aprilie 2014 limitarea accesului la datele prietenilor, aplicată efectiv din 2015, după perioada de grație; Google a anunțat la 20 noiembrie 2019 că targetarea reclamelor electorale se limitează la vârstă, sex și locație generală (cod poștal), întâi în Marea Britanie, apoi în UE și, din 6 ianuarie 2020, în restul lumii ([Google, 20 noiembrie 2019](https://blog.google/technology/ads/update-our-political-ads-policy/)); Twitter a interzis reclamele politice în noiembrie 2019 (X le-a reluat în SUA în 2023), iar Meta a eliminat în ianuarie 2022 opțiunile de targetare detaliată legate de subiecte sensibile, inclusiv convingerile politice și religioase [ultimele două nereverificate]. În UE, Google ([anunț din 14 noiembrie 2024](https://blog.google/company-news/inside-google/around-the-globe/google-europe/political-advertising-in-eu/)) și Meta (de la 6 octombrie 2025) nu mai vând deloc reclame politice ([anunțul Meta din iulie 2025](https://about.fb.com/news/2025/07/ending-political-electoral-and-social-issue-advertising-in-the-eu/)).

### 2.5 Petiții, generare de lead-uri și închirierea listelor de email

**Petiția ca aspirator de date.** O petiție online („Semnează ca să oprim X!”) are adesea un singur scop real: adresa de email, telefonul și codul poștal ale semnatarului. Cel mai mare exemplu recent: în 2024, America PAC (finanțat de Elon Musk) a cerut alegătorilor înscriși din statele-cheie să semneze o petiție, cu 100 de dolari pentru fiecare semnatar din Pennsylvania și o tragere zilnică de un milion de dolari, colectând datele personale ale semnatarilor. Procurorul din Philadelphia, Larry Krasner, a dat în judecată PAC-ul, susținând că este „indiscutabil o loterie ilegală” care îi atrage pe cetățeni să-și cedeze datele de identificare ([NBC News, 28 octombrie 2024](https://www.nbcnews.com/tech/tech-news/philadelphia-da-sues-elon-musk-america-pac-million-dollar-petition-giv-rcna177592)).

**Schimbul și închirierea listelor.** EFF notează că politicile de confidențialitate ale multor politicieni americani permit transmiterea datelor către grupuri cu „puncte de vedere politice similare”; în 2017, campania Clinton și-a transferat lista de email către Comitetul Național Democrat, tranzacție evaluată la 3,5 milioane de dolari ([EFF](https://www.eff.org/deeplinks/2024/04/how-political-campaigns-use-your-data-target-you)). În statele cu inițiative cetățenești, foile de semnături rămân adesea publice și pot fi folosite pentru corespondență și reclame.

**Tiparele manipulative din strângerea de fonduri:**

- **Căsuța bifată din oficiu (WinRed, 2020):** pagina de donații Trump avea din martie 2020 o căsuță pre-bifată pentru donație lunară recurentă și o a doua („money bomb”) pentru o sumă suplimentară. New York Times a relatat în aprilie 2021 rambursări de circa 122 de milioane de dolari, cu o rată de rambursare de 10,7% pentru Trump pe WinRed, față de 2,2% pentru Biden pe ActBlue ([Boston Globe, preluare NYT, 4 aprilie 2021](https://www.bostonglobe.com/2021/04/04/nation/how-trump-steered-supporters-into-unwitting-donations/)).
- **Emailurile politice:** studiul Princeton al lui Mathur și al colaboratorilor (Big Data & Society, 2023), pe peste 300.000 de emailuri de la peste 3.000 de expeditori din ciclul 2020, a găsit tacticile de tip „dark pattern” (expeditori deghizați, conversații false) la 5% și pe cele de tip „clickbait” la 37% din mesajele expeditorului median, rafinate prin teste A/B; a documentat și transmiterea adreselor de email între expeditori, contrar propriilor politici de confidențialitate ([Mathur și colaboratorii](https://bstewart.scholar.princeton.edu/publications/manipulative-tactics-are-norm-political-emails-evidence-100k-emails-2020-us)).

În România, o căsuță pre-bifată nu este consimțământ valabil (GDPR), iar transmiterea listelor către alte organizații fără temei este ⛔.

### 2.6 Datele de televiziune: decodoare, ACR, televiziune conectată

- **Decodoarele (set-top box):** operatorii de cablu și satelit știu ce canal rulează în fiecare gospodărie; datele agregate și anonimizate sunt vândute pentru planificarea reclamelor TV. Deep Root Analytics, firma republicană expusă în 2017, era specializată tocmai în optimizarea cumpărării de spațiu TV pe baza unor astfel de date [specializarea este descrisă în presă].
- **ACR (automatic content recognition):** televizoarele inteligente recunosc ce imagine apare pe ecran și raportează ce se vizionează. În 2017, Vizio a plătit 2,2 milioane de dolari în SUA pentru colectarea acestor date fără consimțământ [nereverificat în această sesiune].
- **Televiziunea conectată (CTV) și televiziunea adresabilă:** reclamele livrate prin aplicațiile de streaming pot ținti o gospodărie, dar nu și pe vecinul ei. Potrivit AdImpact, citat de Digiday, în ciclul 2026 cheltuielile politice totale au atins 12,06 miliarde de dolari (record, primul ciclu de alegeri intermediare peste unul prezidențial), din care 2,66 miliarde pe CTV (+14%) și 1,91 miliarde pe digital (+11%) ([Digiday, 23 noiembrie 2026](https://digiday.com/media-buying/media-buying-briefing-the-midterm-elections-offer-a-window-into-media-buying-for-28/)). Travis Trawick, directorul general al FullPAC, citat acolo: „Banii urmează ceea ce poate fi măsurat.”

## 3. Industria: firmă cu firmă

### 3.1 Infrastructura democrată

**Catalist** (fondată în 2006; Harold Ickes și Laura Quinn sunt indicați de obicei printre fondatori [nereverificat]). Se descrie drept „cel mai vechi «data trust» din politica progresistă”: un fișier național unificat construit din datele oficialilor electorali din toate cele 50 de state și Districtul Columbia, cu înregistrări de peste 20 de ani, îmbunătățit continuu cu datele returnate de clienți. Lucrează doar cu democrați, progresiști și organizații nonprofit de advocacy: „Nu facem lucrări comerciale” ([Catalist, pagina de date](https://catalist.us/data/)). Publică după fiecare ciclu rapoarte „What Happened” despre cine a votat și cum s-a schimbat electoratul.

**NGP VAN / EveryAction (Bonterra).** VAN (Voter Activation Network) a fuzionat în 2010 cu NGP, software-ul de strângere de fonduri al lui Stu Trevelyan (anii de înființare și fondatorii raportați de obicei, 1997 și 2001, sunt [nereverificat]). VAN-ul a devenit sistemul de teren al democraților: liste de uși de bătut, apeluri, aplicația MiniVAN pentru voluntari, sincronizare cu fișierul partidului (VoteBuilder). În august 2021, compania-mamă a fost cumpărată de fondul de investiții Apax Partners, care a creat umbrela Bonterra; în septembrie 2023, Bonterra a concediat cel puțin 20% din personal (peste 200 de oameni), pe fondul plângerilor democraților despre performanță ([The Intercept, 2022](https://theintercept.com/2022/05/10/democrats-campaign-tech-ngp-van-apax/); [The Intercept, 2023](https://theintercept.com/2023/10/05/democrats-campaign-tech-layoffs-2024-bonterra-ngp-van-actionkit/)). Lecția: monopolul unui furnizor privat asupra datelor de teren ale unui partid devine risc strategic.

**TargetSmart.** Furnizor democrat de fișiere de alegători și date de contact. Profilurile de companie îl dau fondat în 1995 la Washington și îi atribuie produse precum VoterBase (peste 263 de milioane de alegători și potențiali alegători) și CellBase (171 de milioane de numere de mobil) [surse secundare, parțial partizane; nereverificat independent]. Parteneriatul cu brokerul de locație Kochava (2019) s-a încheiat după procesul FTC din 2022.

**Firmele de analiză născute din campania Obama 2012:**

- **Civis Analytics** (2013): potrivit propriei pagini, „născută din succesul campaniei Obama 2012” bazat pe date, a început ca firmă de consultanță și a devenit o platformă de știința datelor ([Civis, despre noi](https://www.civisanalytics.com/about)); fondatorul raportat este Dan Wagner, fost director de analiză al campaniei, cu sprijinul lui Eric Schmidt [nereverificat].
- **BlueLabs**, fondată de patru foști analiști ai campaniei Obama 2012 (anul fondării, 2013, este cel raportat curent [nereverificat]); a furnizat analiza campaniei Clinton 2016.
- **Clarity Campaign Labs** (2012 [nereverificat]): modele și analiză pentru campanii democrate.
- **HaystaqDNA**, condusă de Ken Strasma, fost director de targetare în campania Obama 2008, cunoscută pentru modele pe teme (issue models) [nereverificat în această sesiune].

**Hawkfish (2019–2020)**, firma digitală finanțată de Michael Bloomberg, a devenit cunoscută pentru modelul „red mirage”: pe baza unui sondaj pe 17.263 de alegători înscriși (iulie–august 2020), a avertizat că în noaptea alegerilor Trump ar putea părea câștigător (într-un scenariu, 408 la 130 de electori cu doar 15% din voturile prin corespondență numărate), înainte ca voturile prin poștă să întoarcă rezultatul ([Axios, 1 septembrie 2020](https://www.axios.com/2020/09/01/bloomberg-group-trump-election-night-scenarios)) [cifre nereverificate: pagina Axios a blocat accesul automat].

**Swayable**, platformă de testare a reclamelor prin sondaje randomizate, folosită mai ales de campanii democrate; arhiva ei completă din 2018 și 2020 stă la baza celui mai important studiu despre valoarea testării (secțiunea 5.2).

### 3.2 Infrastructura republicană

**Operațiunea de date a RNC.** Comitetul Național Republican a construit în anii 2000 baza Voter Vault, apoi, după înfrângerea din 2012, a investit masiv într-un fișier național și într-un centru de date. Modelarea a fost externalizată către mai multe firme: Raportul UpGuard despre expunerea din 2017 menționează Deep Root Analytics, TargetPoint Consulting și Causeway Solutions ca firme de modelare angajate de RNC ([UpGuard](https://www.upguard.com/breaches/the-rnc-files)).

**Data Trust** (fondată în 2011): entitate privată, apropiată de RNC, care întreține fișierul-mamă de alegători și are de peste un deceniu un acord exclusiv de schimb de liste cu RNC; din 2014 a permis schimbul de date în timp real între campaniile republicane. Pretinde date despre „peste 300 de milioane de persoane” [anul fondării și cifra nereverificate în această sesiune].

**i360** (condusă de Michael Palmer, fost director tehnic al campaniei McCain 2008), finanțată de rețeaua fraților Koch. TIME descria în 2016: nouă doctori în științe care modelează comportamentul alegătorilor, date despre achiziții, steaguri sau pancarte la casă, mașini, animale de companie și istoric de vot; scripturile voluntarilor „se actualizează în timp real” în funcție de gospodăria și persoana care deschide ușa ([TIME](https://time.com/4432432/koch-brothers-voter-data/)). Palmer: 200 de milioane de dolari și 100 de angajați Google nu ar putea reconstrui în unul sau doi ani ce a construit i360 în șapte.

**TargetPoint Consulting** (Alexander Gage) a fost pionierul microtargetării pentru Bush 2004 (secțiunea 4.4). **Causeway Solutions** a fost una dintre firmele de modelare ale RNC.

**Deep Root Analytics** (fondator: Alex Lundry, fost „chief data scientist” la TargetPoint, potrivit UpGuard; anul fondării, 2013, și ceilalți cofondatori raportați, Sara Fagen și Brent McGoldrick, sunt [nereverificat]) a devenit celebră prin expunerea din 2017 a unei baze cu 198 de milioane de alegători (secțiunea 6.1).

**uCampaign** (Thomas Peters) a construit aplicații pentru Ted Cruz 2016, Trump 2016 („America First”), RNC, NRA și o aplicație pro-Brexit. Aplicația Trump cerea imediat după instalare acces la agenda telefonului, iar politica de confidențialitate prevedea că aplicația „poate accesa, colecta și stoca informații personale despre alte persoane disponibile prin lista de contacte” ([Fortune, 28 august 2016](https://fortune.com/2016/08/28/trump-campaign-app-data-security/); [NBC News](https://www.nbcnews.com/politics/2016-election/trump-s-new-app-wants-you-your-data-n640236)). Campania Cruz ar fi spus că datele agendei pot fi urmărite, dar nu le descarcă [nereverificat].

**Phunware** a dezvoltat aplicația campaniei Trump 2020 (prin American Made Media Consultants). AP a relatat că aplicația a fost descărcată de 2,8 milioane de oameni și că un fost angajat a spus despre colectarea datelor: „Intrau oricum, chiar dacă clientul spunea că nu vrea.” Tot AP: American Made Media Consultants, firma prin care lucra campania, a plătit Phunware peste 1,6 milioane de dolari în prima jumătate a lui 2020 și 2,4 milioane în primele nouă luni ale anului ([AP, prin PBS, 17 noiembrie 2020](https://www.pbs.org/newshour/politics/how-this-financially-troubled-startup-helped-power-trump-campaign-communications)).

**WinRed** (platforma republicană de donații; comision de 3,94% pentru donațiile obișnuite și 3,2% pentru cele mari, potrivit [paginii de prețuri](https://support.winred.com/en/articles/3097721-pricing)) și **ActBlue** (echivalentul democrat) sunt, pe lângă procesatoare de plăți, cele mai valoroase baze de date cu donatori din politica americană.

### 3.3 Furnizorii nepartizani și vânzătorii de tehnologie

- **L2** (fosta „Labels & Lists”; anul fondării, în jurul lui 1970, [nereverificat]): fișier național de alegători, vândut ambelor tabere; ICO a găsit fișierele L2 în serverele SCL. EFF citează categorii din catalogul L2 precum „Voter Fraud Belief” (crede în frauda electorală) sau „Ukraine Continue” (susține continuarea ajutorului pentru Ucraina).
- **Aristotle** (1983, frații John și Dean Phillips [nereverificat]): date de alegători și software de conformitate, tot pentru ambele tabere; apare și el în inventarul ICO.
- **El Toro, DSPolitical, Gravy Analytics, Kochava, Foursquare:** furnizori de targetare după IP și locație (DNC a plătit 75.000 de dolari către Foursquare pentru „analiză de date” în ciclul 2020, potrivit The Markup).
- **Furnizorii de mesagerie peer-to-peer** (texte trimise manual de voluntari, câte unul pe rând), integrați cu fișierele de alegători; detalii juridice în secțiunea 4.9.

### 3.4 Cambridge Analytica și SCL Elections: cazul complet

**Cine erau.** SCL Group era o firmă britanică de „comunicare strategică” cu lucrări electorale și militare în multe țări. Cambridge Analytica (CA) a fost creată în 2013 ca brand american al grupului, cu o investiție inițială raportată de circa 15 milioane de dolari de la miliardarul Robert Mercer; Steve Bannon a fost vicepreședinte și membru în consiliu. ICO precizează că „Cambridge Analytica” era brandul sub care operau predominant companiile SCL, iar personalul lucra interschimbabil între ele.

**Cronologie verificată:**

| Data | Eveniment |
| --- | --- |
| 2013–2014 | Aleksandr Kogan, psiholog la Cambridge, construiește aplicația „thisisyourdigitallife”; prin firma GSR, creată pentru contractul cu SCL, colectează date de la circa 300.000 de utilizatori și de la prietenii lor |
| 6 mai 2014 | Kogan cere Facebook să păstreze accesul extins și după mai 2015; cererea este respinsă, dar aplicația continuă să funcționeze în perioada de grație |
| circa 4 iunie 2014 | GSR și SCL Elections semnează contractul de vânzare a datelor sau a datelor modelate; primele patru „valuri” acoperă 2,1 milioane de alegători |
| 2015–2016 | campania Ted Cruz plătește CA peste 5,8 milioane de dolari (după datele FEC citate de Texas Tribune; alte totaluri ajung la 6–6,7 milioane) [nereverificat: FEC și presa americană au blocat accesul] |
| 11 decembrie 2015 | The Guardian relatează legătura dintre datele Facebook și campania Cruz; Facebook cere ștergerea datelor |
| 2016 | campania Trump plătește CA circa 5,9 milioane de dolari (date FEC) [nereverificat]; echipa CA lucrează în operațiunea digitală „Project Alamo” din San Antonio, alături de o echipă RNC |
| septembrie 2016 | Alexander Nix, CEO, la Concordia Summit: firma a putut „să formeze un model care prezice personalitatea fiecărui adult din Statele Unite” (citat de presă) [formularea exactă nereverificată] |
| 3 aprilie 2017 | Nix semnează pentru Facebook un certificat că toate datele GSR au fost șterse; ICO a găsit ulterior confuzie internă despre calitatea ștergerii |
| 17 martie 2018 | The Observer/The Guardian și The New York Times publică mărturia lui Christopher Wylie, fost angajat SCL |
| 19–20 martie 2018 | Channel 4 News difuzează filmările cu cameră ascunsă; Nix este suspendat |
| 4 aprilie 2018 | Facebook estimează că datele a până la 87 de milioane de persoane au fost colectate |
| 10–11 aprilie 2018 | Mark Zuckerberg depune mărturie în Congres |
| mai 2018 | CA și SCL Elections își încetează activitatea și intră în insolvență |
| 24 iulie 2019 | FTC: penalitate de 5 miliarde de dolari pentru Facebook; plângere împotriva CA și acorduri cu Nix și Kogan; SEC: 100 de milioane de dolari pentru Facebook |
| decembrie 2019 | FTC decide unanim că CA a înșelat utilizatorii; acordurile cu Nix și Kogan devin finale (18 decembrie) |
| 2 octombrie 2020 | ICO încheie investigația și publică concluziile finale |

Surse: [ICO, 2020](https://cy.ico.org.uk/media2/migrated/2618383/20201002_ico-o-ed-l-rtl-0181_to-julian-knight-mp.pdf); [FTC, decembrie 2019](https://www.ftc.gov/news-events/news/press-releases/2019/12/ftc-grants-final-approval-settlement-former-cambridge-analytica-ceo-app-developer-over-allegations); [NPR despre CA în 2016](https://www.npr.org/595338116); celelalte date sunt confirmate și în dosarul 05.

**Ce a vândut CA: modelul OCEAN.** Promisiunea comercială era „microtargetarea comportamentală”: fiecare alegător primea scoruri pe cele cinci trăsături de personalitate din modelul OCEAN (Openness, deschidere; Conscientiousness, conștiinciozitate; Extraversion, extraversiune; Agreeableness, agreabilitate; Neuroticism, nevrotism), iar mesajele erau adaptate trăsăturii dominante: de exemplu, un mesaj despre arme bazat pe frică și protecție pentru un nevrotic conștiincios, unul bazat pe tradiție și familie pentru un agreabil închis. Fundamentul științific invocat erau studiile de la Centrul de Psihometrie din Cambridge care arătau că „like”-urile prezic trăsături personale (Kosinski, Stillwell și Graepel, PNAS 2013).

**Ce a găsit ICO în realitate:**

- datele GSR despre circa 30 de milioane de alegători americani au fost potrivite cu bazele SCL după nume, data nașterii și locație, rezultând scoruri de frecvență a votului, partizanat, consecvență și un profil de personalitate;
- s-au calculat scoruri și pe baza unor „like”-uri precum „drepturile homosexualilor”, „Obama cel mai prost președinte din istoria SUA”, „Biblia” sau „National Rifle Association”, apoi s-au format grupuri de oameni similari pentru reclame;
- „nu a fost posibil să se determine” dacă și ce date GSR au fost folosite într-o anumită parte a vreunei campanii; există dovezi că abordări similare au fost folosite cu datele RNC;
- metodele erau biblioteci open-source obișnuite (de exemplu scikit), testate în combinații până se obținea cea mai bună predicție, „fără tehnologie sau procese proprietare”;
- acuratețea pe oameni care nu fuseseră în datele de antrenare era „probabil mult mai mică”, iar în firmă existau „scepticism” și îngrijorare față de declarațiile publice ale conducerii;
- afirmația din marketingul SCL, „peste 5.000 de date per individ pentru 230 de milioane de americani adulți”, „ar fi putut fi o exagerare”;
- CA nu a fost implicată în referendumul Brexit dincolo de unele „întrebări inițiale” despre datele UKIP, iar în serverele SCL nu s-au găsit dovezi de implicare rusă.

**Ce au spus campaniile-client:** potrivit NPR, echipa Cruz a renunțat la profilarea psihologică după primarele din Carolina de Sud, iar un director de comunicare a spus că serviciul nu a adus vreun câștig peste „sosul secret” promis ([NPR](https://www.npr.org/595338116)) [nereverificat: pagina nu a putut fi deschisă]. Brad Parscale, directorul digital Trump, a insistat la *60 Minutes* că nu a folosit psihografie și că aceasta „nu funcționează” ([CBS News, 8 octombrie 2017](https://www.cbsnews.com/news/facebook-embeds-russia-and-the-trump-campaigns-secret-weapon/)); o declarație similară atribuită lui Matt Oczkowski, director de produs la CA, este [nereverificat]. Wylie a susținut contrariul; dovezile documentare (ICO) nu au putut lega date GSR de o acțiune anume.

**Categoria „Deterrence” (Channel 4 News, 28 septembrie 2020).** Channel 4 a obținut baza de date a echipei digitale Trump din 2016: aproape 200 de milioane de alegători, peste 5.000 de fișiere, circa 5 terabytes, 16 state-cheie, fiecare alegător plasat într-una din opt „audiențe”. Una se numea **„Deterrence”** (descurajare), adică oameni pe care campania ar fi vrut să-i vadă stând acasă. Analiza Channel 4:

- 3,5 milioane de americani de culoare erau marcați „Deterrence”; persoanele de culoare (negri, hispanici, asiatici, „alții”) formau 54% din categorie;
- în Georgia, negrii erau 32% din populație, dar 61% din „Deterrence”; în Carolina de Nord, 22% față de 46%; în Wisconsin, 5,4% față de 17%;
- un document confidențial CA arăta targetarea alegătorilor „AA” (afro-americani) cu „Predators video” (clipul cu Hillary Clinton vorbind în 1996 despre „super-prădători”), cu 55.000 de dolari cheltuiți doar în Georgia;
- echipa a cheltuit circa 44 de milioane pe reclame Facebook în 2016 (Channel 4 scrie în lire; alte relatări, pe baza unui document intern Facebook, dau circa 44 de milioane de dolari) și a postat aproape șase milioane de versiuni de mesaje, multe ca „dark posts” (reclame nepublicate pe pagină, vizibile doar publicului țintă).

Parscale a spus pentru PBS Frontline că este „aproape 100% sigur” că nu au rulat campanii care să-i vizeze pe afro-americani; campania Trump, RNC și Casa Albă nu au comentat înainte de difuzare ([Channel 4 News](https://www.channel4.com/news/revealed-trump-campaign-strategy-to-deter-millions-of-black-americans-from-voting-in-2016)). Celelalte șapte categorii și măsura în care lista a fost efectiv folosită nu sunt documentate public. Contextul: în octombrie 2016, un oficial al campaniei declarase pentru Bloomberg: „Avem trei operațiuni majore de suprimare a votului în desfășurare”, vizând liberalii, femeile tinere și alegătorii afro-americani ([Fortune, rezumând Bloomberg](https://fortune.com/2016/10/30/trump-voter-supression-operations/)). Tactica este ⛔ în România (descurajarea votului); o tratăm doar pentru recunoaștere și apărare (secțiunea 7.3).

**Investigația cu cameră ascunsă (Channel 4, martie 2018).** Nix și alți directori au fost filmați vorbind despre capcane cu femei, înscenări de mită și operațiuni prin subcontractori pentru a compromite adversari, iar Mark Turnbull, director general al CA Political, a afirmat despre Kenya: „Am rebranduit întregul partid de două ori, le-am scris manifestul, am făcut două runde de câte 50.000 de chestionare...” ([Privacy International, 27 martie 2018](https://privacyinternational.org/long-read/1708/further-questions-cambridge-analyticas-involvement-2017-kenyan-elections-and-privacy); [The World, 22 martie 2018](https://theworld.org/stories/2018-03-22/cambridge-analyticas-political-work-extends-far-beyond-us)). Firma a spus că filmările au fost editate tendențios și că nu practică mita sau capcanele.

**Martorii-cheie:** Christopher Wylie (audiat în comisia DCMS a Parlamentului britanic în martie 2018 [data exactă nereverificată] și în Comisia juridică a Senatului SUA la 16 mai 2018, în aceeași audiere cu politologul Eitan Hersh, care a explicat limitele reale ale datelor ([Senatul SUA](https://www.judiciary.senate.gov/committee-activity/hearings/cambridge-analytica-and-the-future-of-data-privacy)); carte: *Mindf\*ck*, 2019) și Brittany Kaiser (audiată în comisia DCMS în aprilie 2018 [data exactă nereverificată]; carte: *Targeted*, 2019; apare în documentarul *The Great Hack*, Netflix, 2019). Ambele cărți sunt relatări la persoana întâi, cu interes personal; ICO nu a confirmat toate afirmațiile lor.

**Consecințe juridice:** Facebook: 500.000 de lire (maximul legii britanice vechi, plătit la 4 noiembrie 2019), 5 miliarde de dolari la FTC, 100 de milioane la SEC și 725 de milioane într-un proces colectiv privat (2022) [ultima cifră nereverificată]. SCL Elections a pledat vinovat la 9 ianuarie 2019 pentru că nu a respectat notificarea ICO privind cererea de acces la date a profesorului american David Carroll: amendă de 15.000 de lire, plus 6.000 de lire cheltuieli și o taxă de 170 de lire; scrisoarea ICO din 2020 menționează o amendă de 18.000 de lire ([The Register](https://www.theregister.com/2019/01/09/cambridge_analytica_scl_elections_guilty_plea_ico_21000_fine/)). Nix a fost descalificat 7 ani din funcția de administrator de companie (confirmat de ICO).

**Operațiunile externe ale SCL (avertisment pentru România):**

- **Trinidad și Tobago, 2010:** potrivit OCCRP, campania de tineret „Do So!”, condusă de SCL înaintea alegerilor, îi îndemna pe tinerii trinidadieni de culoare să nu voteze, ca să „crească apatia”; Nix o descrie într-o înregistrare din documentarul *The Great Hack*, iar Sven Hughes, implicat în operațiune, spune că a fost finanțată de Jack Warner și neagă targetarea rasială ([OCCRP](https://www.occrp.org/en/investigations/17198-ex-fifa-executive-jack-warner-financed-election-engineering-campaign-in-trinidad)) ⛔.
- **Kenya, 2013 și 2017:** CA a pretins că a condus campaniile lui Uhuru Kenyatta; ce date despre cetățenii kenyeni au fost colectate nu este clar nici azi ([Privacy International](https://privacyinternational.org/long-read/1708/further-questions-cambridge-analyticas-involvement-2017-kenyan-elections-and-privacy)).
- **Nigeria, 2015:** The Guardian a relatat că CA ar fi primit de la hackeri israelieni emailuri personale ale lui Muhammadu Buhari [relatare de presă, nedovedită în instanță; nereverificată în această sesiune] ⛔.

### 3.5 AggregateIQ (AIQ)

Firmă canadiană din Victoria. La începutul lui 2014, SCL i-a comandat un sistem de gestiune a relațiilor cu alegătorii (CRM) numit RIPON, pentru alegerile americane intermediare din 2014; AIQ a plasat și reclame pe Facebook pentru clienții SCL, iar în 2015–2016 a lucrat cu SCL în primarele prezidențiale. ICO a găsit dovezi ale unei relații foarte strânse (documente care descriau AIQ drept „ramura canadiană a SCL”, facturi Facebook către AIQ plătite direct de SCL); AIQ a negat orice relație dincolo de cea dintre dezvoltator și client ([ICO, 2020](https://cy.ico.org.uk/media2/migrated/2618383/20201002_ico-o-ed-l-rtl-0181_to-julian-knight-mp.pdf)). În campania Brexit, AIQ a primit circa 3,5 milioane de lire de la patru grupuri pro-ieșire și a fost prima companie care a primit de la ICO o notificare de conformare în baza GDPR (2018); comisarii canadieni pentru viața privată au constatat în 2019 că a folosit datele alegătorilor britanici dincolo de scopurile consimțite (detalii în dosarul 05, secțiunea 3.5).

### 3.6 Platformele ca parteneri de date

- **Personal „încorporat” (embeds):** Parscale a declarat la *60 Minutes* (octombrie 2017) că Facebook a trimis angajați care lucrau în biroul campaniei mai multe zile pe săptămână și că i-a vrut republicani; tot el a spus că rulau în medie 50.000–60.000 de variante de reclamă pe zi, iar întrebat de 100.000 a confirmat: „Programatic. Într-o zi.” ([CBS News, 8 octombrie 2017](https://www.cbsnews.com/news/facebook-embeds-russia-and-the-trump-campaigns-secret-weapon/)). Cercetarea lui Kreiss și McGregor (Political Communication, 2018) a documentat cum Facebook, Google, Twitter și Microsoft au lucrat direct cu campaniile din 2016, ca furnizori activi de servicii, nu ca observatori neutri [detaliile pe fiecare campanie nereverificate în această sesiune].
- **Verdictul din interior:** Andrew Bosworth, vicepreședinte Facebook, a scris într-un memoriu intern din decembrie 2019, făcut public de New York Times la 7 ianuarie 2020, că Trump a fost ales pentru că a făcut „cea mai bună campanie de publicitate digitală” pe care a văzut-o vreodată, fără dezinformare sau farse ([CNBC, 7 ianuarie 2020](https://www.cnbc.com/2020/01/07/top-facebook-exec-says-trump-ran-best-digital-ad-campaign-ever-in-2016.html)).
- **Ce rămâne după 2025 în UE:** Meta și Google nu mai vând reclame politice în UE; TikTok și LinkedIn nu le acceptau oricum. Platformele rămân parteneri de date doar pentru conținut organic (statistici de pagină) și pentru instrumentele lor de transparență (bibliotecile de reclame, rapoartele DSA).

### 3.7 Tabelul firmelor

| Firmă | Tabără | Ani | Ce a făcut | Controversă |
| --- | --- | --- | --- | --- |
| Catalist | democrată/progresistă | din 2006 | fișier național unificat, modele, rapoarte post-electorale | puterea unui singur furnizor; nicio controversă majoră verificată |
| NGP VAN / EveryAction | democrată | fuziune în 2010 | fundraising, teren, MiniVAN, VoteBuilder | preluare de fondul Apax (2021); concedieri și plângeri despre performanță (2023) |
| TargetSmart | democrată | din 1995 [nereverificat] | fișier de alegători, telefoane, donatori | parteneriat cu Kochava (date de locație), încheiat după procesul FTC |
| Civis, BlueLabs, Clarity, HaystaqDNA | democrată | 2008–2013 | modelare, testare, analiză | fără scandal major verificat |
| Hawkfish | democrată | 2019–2020 | digital, modelul „red mirage” | dependența de un singur finanțator (Bloomberg) |
| Swayable | în principal democrată | activă în 2018–2020 | testarea reclamelor prin experimente | niciuna verificată |
| RNC Data Center, Data Trust | republicană | din 2011 (Data Trust) | fișier-mamă, schimb de date între campanii | datele Data Trust, expuse prin Deep Root (2017) |
| i360 | republicană (rețeaua Koch) | din ~2009–2011 | date de consum, modele, aplicații de teren | influența unei rețele de donatori asupra infrastructurii unui partid |
| TargetPoint, Causeway, Deep Root | republicană | anii 2000–2017+ | microtargetare Bush 2004; modele RNC; targetare TV | Deep Root: 198 de milioane de înregistrări expuse public |
| Cambridge Analytica / SCL | republicană (SUA) și clienți străini | 2013–2018 | psihografie, reclame, Project Alamo | date Facebook obținute fără consimțământ; „Deterrence”; operațiuni externe |
| AggregateIQ | Brexit și republicani | ~2014–2018 | CRM RIPON, reclame Facebook | prima notificare GDPR a ICO; folosirea datelor dincolo de scop |
| uCampaign, Phunware | republicană | 2016–2020 | aplicații de campanie, date de locație | colectarea agendei telefonului; date de locație cumpărate |
| L2, Aristotle | nepartizane | din ~1970 și 1983 | fișiere de alegători, conformitate | datele lor au ajuns în serverele SCL |
| El Toro, Gravy, Near, Kochava | nepartizane | anii 2010–2020 | targetare după IP și locație | acțiuni FTC (Gravy, Mobilewalla, Kochava); cazul Planned Parenthood |
| Acxiom, Experian, Epsilon, LiveRamp, Oracle | comerciale | decenii | date de consum și identitate | Oracle: 115 milioane în procesul colectiv și ieșirea din publicitate |

## 4. Tehnicile: cum au fost folosite datele

### 4.1 Potrivirea și îmbogățirea fișierului

Primul pas al oricărei operațiuni americane este **rezolvarea identității** (identity resolution): aceeași persoană apare în fișierul de alegători, în lista de donatori, în baza de consum și în lista de email cu grafii diferite ale numelui și adrese vechi. Furnizorii normalizează adresele, urmăresc mutările și potrivesc înregistrările după nume, adresă și dată de naștere; ICO descrie exact această potrivire între datele GSR și bazele SCL. Rezultatul este un „dosar” per alegător, cu sute de câmpuri.

**În România:** ⛔ pentru date despre alegători fără temei legal; ✅ pentru deduplicarea propriei baze CRM, construită pe consimțământ (aceeași persoană înscrisă de două ori, la eveniment și pe site).

### 4.2 Scorurile modelate

Fiecare alegător primește probabilități între 0 și 1: **sprijin** (support score: cât de probabil este să voteze candidatul), **participare** (turnout score), **persuadabilitate** (cât de probabil este să-și schimbe opțiunea dacă e contactat) și **scoruri pe teme**. Fișierul „All Scores” expus de Deep Root avea 46 de coloane de acest fel: votul probabil pentru Obama sau Romney în 2012 și pentru Clinton sau Trump în 2016, acordul cu politica externă „America First”, cu abrogarea Obamacare, cu oprirea imigrației ilegale, cu taxe mai mici sau cu ideea că „combustibilii fosili sunt importanți pentru securitatea energetică” ([UpGuard](https://www.upguard.com/breaches/the-rnc-files)). Modelele se antrenează pe sondaje telefonice mari (zeci de mii de interviuri), apoi se aplică întregului fișier.

**Logica de folosire (grila clasică):** sprijin mare și participare mică = mobilizare; sprijin mediu și persuadabilitate mare = persuasiune; sprijin mic = nu cheltui bani. **În România:** ⛔ la nivel de persoană (opinii politice deduse = date speciale); ✅ la nivel de secție de votare, din rezultate și prezență publice (secțiunea 7.2).

### 4.3 Modelele de persuasiune (uplift) și testele randomizate

Un model obișnuit prezice cine te susține; un model de **uplift** prezice cine își schimbă comportamentul *din cauza* contactului. Se construiește dintr-un experiment: o parte aleatorie a listei primește mesajul, cealaltă nu, iar diferența dintre grupuri, pe subgrupuri, arată unde contactul are efect. Campania Obama 2012 a folosit astfel de experimente pentru a decide pe cine sună și ce reclame TV cumpără (detalii în dosarul 05, secțiunea 2.5). **În România:** ✅ experimentele pe secții sau pe zone (de exemplu, cartiere vizitate versus nevizitate, comparate după prezența oficială pe secție) nu cer date personale.

### 4.4 Segmentarea: de la Bush 2004 la „microtendințe”

- **Bush 2004 (TargetPoint, Alexander Gage):** a combinat listele de alegători cu date de consum și sondaje pentru a găsi segmente neglijate. Contractul a costat 3,25 milioane de dolari; între grupurile identificate erau „Flag and Family Republicans” (republicani ai steagului și familiei) și „Tax and Terrorism Moderates” (moderați preocupați de taxe și terorism). Strategul Matthew Dowd a susținut că modelele aveau circa 90% acuratețe, afirmație care nu provine dintr-o măsurare independentă ([Chris Cillizza, Washington Post, 5 iulie 2007, republicat de NBC News](https://www.nbcnews.com/id/wbna19604809)).
- **Mark Penn, *Microtrends* (Twelve, 2007, cu E. Kinney Zalesne):** teza că 1% din populație (circa 3 milioane de americani) poate forma o „microtendință” cu efect politic sau comercial; cartea descrie 75 de astfel de grupuri ([NPR, 2007](https://www.npr.org/2007/09/13/14394898/pollsters-book-ids-societys-microtrends)) [pagina NPR nu a putut fi deschisă; descriere din surse secundare].

**În România:** ✅ segmentarea pe secții, cartiere, grupe de vârstă agregate și pe comunități reale (asociații de proprietari, piețe, parohii ca spații publice, cluburi sportive), nu pe dosare individuale.

### 4.5 Targetarea psihografică (OCEAN)

Ideea: să adaptezi mesajul la personalitatea estimată a fiecărui om (secțiunea 3.4). Dovezile sunt discutate în secțiunea 5. Statut: ⛔ pe date personale fără consimțământ; un echivalent legal este scrierea mai multor variante de mesaj pentru **motivații diferite** (siguranță, mândrie locală, economie, corectitudine) și testarea lor pe canale proprii, unde oamenii aleg singuri ce urmăresc ✅.

### 4.6 Publicul asemănător (lookalike) și retargetarea

**Lookalike:** platforma găsește oameni asemănători celor din lista încărcată. **Retargetarea:** cine a vizitat site-ul campaniei sau a văzut un clip este urmărit apoi cu reclame. Ambele presupun prelucrarea datelor personale pentru publicitate politică. **În România:** ⛔ în forma americană (art. 18 TTPA cere date colectate direct, consimțământ explicit separat și interzice profilarea pe date speciale); în practică, platformele mari nici nu mai vând reclame politice în UE.

### 4.7 „Dark posts” și testarea masivă a variantelor

Un „dark post” este o reclamă care nu apare pe pagina publică a candidatului, ci doar în fluxul publicului țintă. Campania Trump 2016 a rulat zeci de mii de variante pe zi (Parscale) și aproape șase milioane în total (Channel 4); variantele difereau prin titlu, imagine, culoarea butonului, mesaj. Avantajul real nu era „mesajul secret”, ci **învățarea rapidă**: algoritmul de licitație al platformei favorizează reclamele care generează reacții, deci variantele câștigătoare costau mai puțin.

**În România:** reclamele politice nedeclarate sunt ⛔ (TTPA cere etichetă, notă de transparență și înregistrare în repozitoriu). ✅ Echivalentul legal: testarea variantelor de **conținut organic** pe paginile proprii (aceeași idee în 3–5 formulări, publicate la ore comparabile) și a variantelor de **newsletter** pe lista proprie, cu metrici clare.

### 4.8 Demobilizarea și „suprimarea” votului (⛔, doar cunoaștere)

**Ce este:** mesaje trimise susținătorilor probabili ai adversarului nu ca să-i convingă, ci ca să-i facă să nu mai meargă la vot: dezgust față de candidatul lor, sentimentul că „votul nu contează”, informații false despre data sau locul votului. **Cazuri documentate:** declarația din 2016 despre „trei operațiuni majore de suprimare a votului”; categoria „Deterrence” din baza Trump 2016 (Channel 4, cu rezervele de verificare de mai sus); campania „Do So!” din Trinidad (2010); robocall-ul cu vocea clonată a lui Joe Biden din New Hampshire (ianuarie 2024), care îi îndemna pe democrați să nu voteze în primare. **De ce funcționează uneori:** este mai ușor să scazi entuziasmul unui alegător nesigur decât să-i schimbi opțiunea; efectul e greu de măsurat și ușor de negat. **Consecințe:** în cazul New Hampshire, consultantul Steve Kramer a primit de la FCC o amendă de 6 milioane de dolari (septembrie 2024), operatorul Lingo Telecom a plătit 1 milion, dar un juriu l-a achitat pe Kramer de toate acuzațiile penale în iunie 2025 ([WBUR](https://www.wbur.org/news/2025/06/16/biden-ai-robocall-new-hampshire-steven-kramer-not-guilty)). În România, descurajarea votului prin informații false, intimidare sau mesaje care țintesc grupuri pentru a le ține acasă este ⛔; cum o recunoașteți și ce faceți: secțiunea 7.3.

### 4.9 Mesageria text peer-to-peer (P2P) cu date potrivite

În SUA, legea TCPA cere consimțământ prealabil pentru apelurile și mesajele trimise către telefoane mobile cu un sistem automat de apelare („autodialer”) sau cu voce artificială. Platformele P2P, în care un voluntar apasă „trimite” pentru fiecare mesaj către numere din fișierul de alegători îmbogățit, s-au răspândit tocmai pentru a rămâne în afara acestei definiții. Decizia Curții Supreme *Facebook v. Duguid* (2021) a îngustat „autodialer”-ul la echipamentele care generează numere aleatoriu sau secvențial, astfel încât gradul de intervenție umană nu mai este criteriul decisiv (ghidul [Alliance for Justice, revizuit 2025](https://afj.org/wp-content/uploads/2016/02/RulesofRobocalling_Guide_Revised-2025.pdf)). FCC a adoptat la 2 februarie și a publicat la 8 februarie 2024 decizia declarativă FCC 24-17, potrivit căreia vocile generate de inteligența artificială sunt „artificiale” în sensul TCPA, deci cer consimțământ ([FCC, decizia 24-17](https://docs.fcc.gov/public/attachments/FCC-24-17A1.pdf)). Apelurile politice sunt exceptate de la registrul național „Do Not Call”.

**În România:** ⛔ SMS sau WhatsApp către numere cumpărate, extrase din grupuri sau „potrivite” din alte baze; ✅ mesaje către cei care s-au abonat explicit, cu opțiunea „STOP” în fiecare mesaj (autoritatea franceză CNIL a anunțat la 18 decembrie 2025 cinci sancțiuni simplificate, în total 23.500 de euro, pentru prospectarea politică din alegerile europene și legislative anticipate din 2024; doi candidați nu ofereau o opțiune efectivă de dezabonare de la SMS-uri, iar alte cazuri priveau temeiul legal, folosirea numerelor pacienților de către un medic, informarea, o cerere fără răspuns și un email cu destinatarii vizibili: [comunicatul CNIL](https://www.cnil.fr/fr/node/167881)).

### 4.10 Aplicațiile „de la prieten la prieten”

Varianta Obama 2012: susținătorul îi contactează personal pe prietenii sugerați de aplicație (din datele Facebook ale prietenilor). Varianta uCampaign/Phunware: aplicația cere agenda telefonului și o încarcă. Ambele exploatează **încrederea interpersonală**, cel mai puternic canal de persuasiune, dar cu datele unor oameni care nu și-au dat acordul. **În România:** ⛔ încărcarea agendei sau citirea datelor prietenilor; ✅ **organizarea relațională** în varianta legală: voluntarul primește un îndemn generic („scrie-le personal la cinci prieteni din cartier”), mesajul pleacă din telefonul lui, către oameni pe care îi alege el, iar campania nu vede și nu stochează contactele.

### 4.11 Listele de email și strângerea de fonduri testată A/B

Campania Obama 2012 a testat sistematic subiecte, texte și sume sugerate: emailul din 26 iunie 2012 cu subiectul „I will be outspent” („Voi fi depășit la cheltuieli”) ar fi învins 17 variante și ar fi strâns peste 2,6 milioane de dolari, potrivit datelor de testare citate de Joshua Green în Bloomberg Businessweek [cifre nereverificate: Bloomberg a blocat accesul] ([ProPublica a arhivat emailul, semnat „Barack”, în trei variante](https://projects.propublica.org/emails/mailings/i-will-be-outspent.html)). Partea întunecată a aceleiași mașini: căsuțe pre-bifate, urgențe false, expeditori deghizați (secțiunea 2.5). **În România:** ✅ testarea subiectelor și a textelor pe lista proprie de abonați; ⛔ liste cumpărate; ⚠️ urgențele artificiale (legale, dar erodează încrederea și pot fi practici comerciale înșelătoare dacă se cer bani).

### 4.12 Aplicațiile de teren (door-knocking)

MiniVAN (democrați), aplicațiile i360 și ale RNC le dau voluntarilor lista de uși, scriptul și formularul de răspuns; răspunsurile se sincronizează înapoi în fișierul central. i360 adapta scriptul după persoana care deschidea ușa (TIME). **În România:** ✅ aplicații de teren care înregistrează **agregat** (secția, strada, numărul de uși, numărul de conversații, temele ridicate) și nominal **doar** pentru cei care își dau acordul pe loc (formular de înscriere ca voluntar sau abonat). ⛔ fișe cu opinia politică a fiecărei gospodării fără consimțământ.

### 4.13 Geofencing și targetarea după IP

Descrise în secțiunea 2.3. **În România:** ⛔ pentru campanii; singura formă apropiată și legală este **publicitatea contextuală** pe site-uri locale care acceptă reclame politice conforme TTPA (reclama apare în secțiunea de știri locale, nu după cine este cititorul) ⚠️ (verificați că site-ul nu adaugă targetare comportamentală).

### 4.14 Conținutul personalizat cu inteligență artificială (2024–2026)

- **2024 [nereverificat în această sesiune]:** potrivit NPR, principala folosire a IA în campaniile americane au fost meme-urile și comentariul vizual; campania Biden a declarat că folosește IA generativă doar pentru productivitate (analiză de date, cod), iar democrații au folosit instrumente de redactare a emailurilor de fundraising, precum Quiller. Adopția a fost descrisă drept „dezamăgitoare” față de așteptări.
- **2026:** potrivit PolitiFact, circa 187 de milioane de dolari au fost cheltuiți pentru promovarea a aproximativ 300 de reclame generate sau îmbunătățite cu IA, de peste 3.000 de ori mai mult decât circa 50.000 de dolari în 2024; circa 90% au venit din tabăra republicană; 31 de state reglementează deepfake-urile în mesajele politice (NCSL); campaniile și-au adaptat mesajele astfel încât asistenții conversaționali (chatboți) să le redea când alegătorii întreabă despre candidați ([PolitiFact, prin Poynter, 11 noiembrie 2026](https://www.poynter.org/fact-checking/2026/ai-generated-political-ads-2026-midterm-elections/)).
- **Ce spune știința:** mesajele GPT-4 sunt persuasive, dar personalizarea după profilul individual nu a adus un câștig semnificativ față de mesajele generice bine scrise (secțiunea 5.2).

**În România:** ✅ IA pentru redactare, traduceri, rezumate de ședințe, analiză de feedback agregat, cu verificare umană; ⚠️ imagini generate în materiale de campanie (marcare clară, conform AI Act art. 50 și TTPA); ⛔ deepfake-uri cu persoane reale sau personalizare pe profiluri politice individuale fără temei.

### 4.15 Tabelul tehnicilor

| Tehnică | Date folosite | Pârghie psihologică | Dovezi de eficacitate | Statut în România | Alternativa legală |
| --- | --- | --- | --- | --- | --- |
| Potrivire și îmbogățire | fișier de alegători, date de consum | niciuna (infrastructură) | condiție pentru tot restul; valoare reală la mobilizare | ⛔ | deduplicarea CRM-ului consimțit ✅ |
| Scoruri de sprijin și participare | sondaje mari, istoric de vot | niciuna (alocare) | bune pentru alocare; erori mari la persoană | ⛔ la persoană | scoruri pe secție din date publice ✅ |
| Uplift și teste randomizate | liste, rezultate de experiment | variază | singura metodă care măsoară cauzalitatea | ⛔ pe liste neconsimțite | experimente pe zone și secții ✅ |
| Segmentare (Bush 2004, Penn) | consum plus sondaje | identitate de grup | utilă pentru mobilizare; „90%” e autodeclarat | ⛔ pe dosare | segmente agregate pe secții ✅ |
| Psihografie OCEAN | „like”-uri, chestionare | personalitate, frică | efecte mici, contestate; ICO: exagerată | ⛔ | variante de mesaj testate pe canale proprii ✅ |
| Lookalike și retargetare | listă încărcată, cookie-uri | familiaritate, repetiție | eficiente comercial; neclar politic | ⛔ | conținut organic și newsletter ✅ |
| „Dark posts” și mii de variante | date de platformă | atenție, emoție | avantaj de cost prin optimizare | ⛔ nedeclarate | reclame etichetate pe site-uri locale ⚠️ |
| Demobilizare | profiluri ale adversarului | dezgust, cinism, frică | efect greu de măsurat | ⛔ | niciuna; doar apărare ✅ |
| P2P texting | telefoane din fișier | apel personal | contact direct mai eficient decât reclama | ⛔ fără consimțământ | SMS doar către abonați, cu STOP ✅ |
| Aplicații prieten-la-prieten | agende, date ale prietenilor | încredere interpersonală | contactul de la cunoscuți e cel mai puternic | ⛔ colectarea | organizare relațională fără colectare ✅ |
| Email A/B și fundraising | listă proprie | urgență, reciprocitate | foarte eficient pentru bani | ✅ pe lista proprie; ⚠️ urgențele false | idem, cu reguli etice ✅ |
| Geofencing, IP | locație, IP | context | eficiență autodeclarată de vânzători | ⛔ | publicitate contextuală pe site-uri locale ⚠️ |
| IA personalizată | profiluri, prompturi | potrivire percepută | fără câștig peste mesajul generic bun | ⛔ pe profiluri | IA pentru producție, cu verificare ✅ |

## 5. Psihologia și dovezile: ce a funcționat de fapt

### 5.1 Personalitatea dedusă din date: ce s-a demonstrat și ce nu

- **S-a demonstrat** că urmele digitale permit estimarea unor trăsături. Din „like”-uri, Kosinski, Stillwell și Graepel (PNAS, 2013) au ghicit preferința democrat sau republican în 85% din cazuri (dosarul 05, secțiunea 3.1). Matz și colegii (PNAS, 2017) au livrat reclame comerciale potrivite cu extraversia sau cu deschiderea către peste 3,5 milioane de oameni, țintiți prin „like”-uri tipice pentru fiecare trăsătură (de exemplu, serialul „Stargate” pentru introvertiți): până la 40% mai multe clicuri și până la 50% mai multe achiziții decât reclamele nepotrivite ([articolul Matz și colegii](https://pmc.ncbi.nlm.nih.gov/articles/PMC5715760)).
- **Nu s-a demonstrat** că efectul se transferă la vot. Eckles, Gordon și Johnson (PNAS, 2018) au arătat că algoritmul de livrare al Facebook putea produce singur o parte din diferențe; reclamele erau de produse, nu politice; un clic nu este un vot.

**Concluzie de lucru:** personalitatea este o pârghie reală în marketing, cu efecte mici și dependente de context; „controlul minții” a fost un argument de vânzare.

### 5.2 Persuasiunea: efecte mici, dar variabile, deci testarea are valoare

- **Kalla și Broockman (APSR, online din septembrie 2017; număr din 2018):** într-o meta-analiză de 40 de experimente plus 9 experimente noi, efectul mediu al contactului de campanie (ușă, telefon, poștă) asupra opțiunii de vot în alegerile generale a fost zero. Excepțiile identificate: (1) când un candidat adoptă poziții neobișnuit de nepopulare, iar campania investește masiv în identificarea persuadabililor; (2) contactul făcut devreme, măsurat imediat, care se stinge până în ziua votului. Efecte mai mari în primare și la referendumuri sunt sugerate de alte studii [nereverificat în această sesiune].
- **Coppock, Hill și Vavreck (2020):** 59 de experimente desfășurate în timp real în 2016 au găsit efecte mici ale reclamelor, indiferent de context, mesaj, emițător sau receptor.
- **Hewitt și colegii (APSR, 2024):** arhiva Swayable, cu 146 de experimente, 617 reclame, 51 de campanii și peste 500.000 de respondenți (2018 și 2020). Efectul mediu este mic, dar variază („este obișnuit ca reclamele să fie cu 50% mai puțin sau mai mult persuasive”, scriu autorii): abaterea standard a efectelor reale este circa jumătate din efectul mediu, deci o reclamă aflată cu două abateri standard peste medie are un efect aproape dublu față de medie (calcul propriu din cifrele autorilor). Teoriile obișnuite (ton negativ sau pozitiv, mesager, fapte, emoție) prezic prost care reclamă câștigă. Autorii estimează că merită alocate experimentelor circa 10–13% din bugetul media ([articolul Hewitt și colegii](https://doi.org/10.1017/s0003055423001387)).

**Pentru alegerile locale [ipoteză de lucru]:** alegerea primarului seamănă mai puțin cu o prezidențială americană (candidați mai puțin cunoscuți, repere de partid mai slabe, teme concrete), deci contactul și mesajul pot conta mai mult; nu există experimente românești publicate care să o confirme.

### 5.3 Microtargetarea măsurată direct

- **Tappin și colegii (PNAS, 2023):** în primul studiu, alegerea mesajului potrivit pentru fiecare subgrup a produs un efect de 5,96 puncte procentuale, față de 3,48 pentru cel mai bun mesaj unic (circa 70% mai mult) și 1,79 pentru un mesaj ales la întâmplare. Avantajul a apărut mai ales la una dintre cele două teme, iar targetarea pe o singură variabilă (de exemplu partizanatul) a funcționat la fel de bine sau mai bine decât pe mai multe. În al doilea studiu, cu 48 de mesaje pe 36 de teme, avantajul nu s-a confirmat (12,30 față de 15,42, diferență nesemnificativă) ([articolul Tappin și colegii](https://pmc.ncbi.nlm.nih.gov/articles/PMC10288628)).
- **Hackenburg și Margetts (PNAS, 2024):** pe 8.587 de participanți, mesajele scrise de GPT-4 au fost persuasive, dar versiunile personalizate după profilul fiecăruia nu au fost semnificativ mai persuasive decât cele generale (4,83 față de 6,20 puncte procentuale; p = 0,226) ([articolul Hackenburg și Margetts](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11181035/)).

**Lecția:** câștigul vine din găsirea mesajului bun pentru câteva grupuri mari, ceea ce se poate face cu sondaje și date agregate, fără dosare individuale.

### 5.4 Experimentele Meta din 2020

- **Dezactivarea conturilor:** circa 35.000 de utilizatori (19.857 pe Facebook, 15.585 pe Instagram) și-au dezactivat conturile în ultimele șase săptămâni dinaintea alegerilor. Participarea politică (mai ales cea online) a scăzut; prezența la vot, polarizarea și percepția legitimității nu s-au schimbat; dezactivarea Facebook nu a avut un efect semnificativ asupra indicelui de cunoștințe politice (analizele secundare sugerează mai puține cunoștințe despre știrile generale și, posibil, mai puțină credință în dezinformare); o posibilă scădere a votului declarat pentru Trump a rămas sub pragul de semnificație preînregistrat ([studiul din PNAS, 13 mai 2024](https://www.pnas.org/doi/10.1073/pnas.2321584121)).
- **Eliminarea reclamelor politice:** 36.906 utilizatori Facebook și 25.925 Instagram nu au mai văzut reclame politice timp de șase săptămâni. Nu s-au detectat efecte asupra cunoștințelor, polarizării, încrederii în legitimitatea alegerilor, participării (inclusiv donații), imaginii candidaților sau prezenței. Majoritatea reclamelor prezidențiale țineau proprii susținători, iar cele mai frecvente erau cele de strângere de fonduri ([Allcott, Gentzkow, Levy și colegii, Nature Human Behaviour, 2 martie 2026](https://www.nature.com/articles/s41562-025-02328-w)).

**Lecția:** într-o campanie saturată, reclama suplimentară mută foarte puțin; reclamele au servit mai ales la bani și la mobilizarea propriei baze.

### 5.5 Unde datele chiar mută: mobilizare, bani, alocare

- **Presiunea socială:** în experimentul Gerber, Green și Larimer (APSR, 2008), scrisoarea care arăta cine din gospodărie și din vecinătate votase la alegerile anterioare a crescut prezența de la 29,7% la 37,8%, adică cu 8,1 puncte procentuale. Varianta americană folosește istoricul individual de vot, deci este ⛔ și imposibilă în România. **Varianta legală ✅:** norma socială descriptivă pe date publice agregate („La secția noastră, aproape jumătate dintre vecini au votat în 2024; hai să fim mai mulți”), cu cifra exactă luată din datele AEP.
- **Rețeaua socială:** experimentul Facebook din 2010 (Bond și colegii, Nature, 2012), pe 61 de milioane de utilizatori, a estimat circa 340.000 de voturi în plus (circa 60.000 direct și 280.000 prin contagiune socială), prin mesajul care arăta fețele prietenilor care votaseră. Varianta legală: organizarea relațională (secțiunea 4.10).
- **Banii:** testarea emailurilor are cel mai bun randament măsurat (secțiunea 4.11); în România, aceeași disciplină servește mai ales la recrutarea de voluntari și la prezența la evenimente.
- **Alocarea:** campaniile americane decid unde merg pe baza registrelor publice (Hersh, secțiunea 2.1); echivalentul românesc este harta pe secții (dosarul 05, secțiunea 6.3).

### 5.6 Datele ca argument de vânzare

| Afirmația vânzătorului | Ce s-a constatat |
| --- | --- |
| SCL: „peste 5.000 de date per individ pentru 230 de milioane de americani” | ICO: „ar fi putut fi o exagerare” |
| Nix (2016): un model care prezice „personalitatea fiecărui adult” din SUA | ICO: metode standard, acuratețe reală „probabil mult mai mică”; Cruz a renunțat |
| i360: „1.800 de date unice despre toți cei 270 de milioane de americani” | nicio evaluare independentă publică |
| El Toro: potrivire IP „la un nivel de încredere de 95%” și o garanție de rambursare a jumătate din bani | o clientă din 2022: efect „nu prea mare” |
| Campania Bush (2004): modele TargetPoint cu circa 90% acuratețe (Dowd) | afirmație relatată de presă, nemăsurată independent |
| Brokerii ca motor al politicii | Acxiom: licențierea politică sub 1% din afaceri (The Markup) |

**Regula pentru agentul de date:** orice furnizor care promite „targetare psihologică”, „mii de date per alegător” sau „acuratețe de 90%” trebuie să arate (1) un test randomizat cu grup de control, (2) sursa și temeiul legal pentru fiecare categorie de date, (3) cine este operator și cine împuternicit. Fără ele, refuzați.

## 6. Scandaluri și reglementare

### 6.1 Cronologia scandalurilor de date

**Deep Root Analytics (iunie 2017), în detaliu.** Cercetătorul Chris Vickery (UpGuard) a găsit la 12 iunie 2017 un spațiu de stocare Amazon numit „dra-dw”, configurat public: 1,1 terabytes descărcabili liber și circa 24 de terabytes protejați, cu date despre peste 198 de milioane de alegători americani. Firma l-a securizat în noaptea de 14 iunie. Datele includeau nume, date de naștere, adrese, telefoane, partid, statutul înregistrării, marcajul „Do Not Call”, etnia și religia modelate și fișierul „All Scores” cu 46 de scoruri (secțiunea 4.2); directoarele purtau nume care trimit la alte firme republicane („target_point”, „data_trust”). NPR a corectat ulterior că datele aparțineau Deep Root, nu RNC; firma a spus că nu are dovezi că altcineva le-ar fi accesat ([UpGuard](https://www.upguard.com/breaches/the-rnc-files); [NPR](https://www.npr.org/2017/06/19/533551243/firm-contracted-by-rnc-left-millions-of-voter-files-unsecured-online)). **Lecția:** cel mai mare risc al unei baze politice nu este un hacker sofisticat, ci o setare greșită.

| Data | Cazul | Ce s-a întâmplat | Urmări |
| --- | --- | --- | --- |
| 2012 (dezvăluit în 2018) | Obama, „targeted sharing” | circa 1 milion de susținători au dat acces la datele lor Facebook; campania a văzut și rețelele lor de prieteni | fără sancțiuni; Facebook a închis accesul la datele prietenilor (2014–2015) |
| 2014–2015 | Kogan, GSR și SCL | până la 87 de milioane de profiluri; date despre circa 30 de milioane de alegători | scandalul din 2018 (secțiunea 3.4) |
| iunie 2017 | Deep Root | 198 de milioane de înregistrări expuse | securizare în două zile; fără dovezi de acces terț |
| martie 2018 | Cambridge Analytica | dezvăluiri Observer, New York Times, Channel 4 | închiderea firmei (mai 2018); amenzi pentru Facebook |
| 2018 | Emma's Diary (Marea Britanie) | o firmă de servicii pentru mame a vândut prin Experian date folosite de Partidul Laburist în 2017 [legătura cu laburiștii nereverificată] | ICO: 140.000 de lire, plătite în august 2018 |
| iulie 2019 | FTC și Facebook | încălcarea angajamentelor de confidențialitate | 5 miliarde de dolari |
| 2020–2021 | WinRed | căsuțe pre-bifate pentru donații recurente | circa 122 de milioane rambursate (secțiunea 2.5) |
| septembrie 2020 | „Deterrence” | 3,5 milioane de afro-americani în categoria de descurajare | negat de campanie (secțiunea 3.4) |
| ianuarie 2024 | robocall-ul cu vocea clonată a lui Biden | descurajarea votului în primare | FCC: 6 milioane de dolari; achitare penală în 2025 |
| februarie 2024 | Near și Veritas Society | vizitatorii a 600 de clinici, țintiți cu reclame | dezvăluit de senatorul Wyden |
| decembrie 2024 | FTC, Gravy și Mobilewalla | vânzarea de caracteristici sensibile deduse din locație | ordine finale în ianuarie 2025 |
| decembrie 2024 | România, prezidențialele | rețea TikTok, influenceri plătiți nedeclarați | anularea alegerilor (secțiunea 6.4) |

### 6.2 SUA: de ce aproape totul era legal

- nu există o lege federală generală a datelor personale, iar legile statale exceptează adesea organizațiile politice [regulă generală; diferă de la stat la stat];
- fișierul de alegători este public prin lege statală, cu interdicții de folosire comercială;
- apelurile politice sunt exceptate de la registrul „Do Not Call”, iar TCPA cere consimțământ doar pentru apeluri și mesaje automate sau cu voce artificială (secțiunea 4.9);
- FTC sancționează brokerii pentru practici neloiale, nu campaniile pentru targetare;
- 31 de state reglementează deepfake-urile politice (secțiunea 4.14).

Controlul a venit mai ales din presă, cercetători, platforme și procese, nu din regulatori.

### 6.3 UE: de ce lanțul american este interzis

- **GDPR, art. 9:** opiniile politice sunt date speciale. Comitetul European pentru Protecția Datelor (CEPD) precizează că derogarea pentru datele „făcute publice în mod vădit” nu poate legitima datele deduse și scrie că profilarea legată de mesaje de campanie țintite poate, în anumite circumstanțe, produce „efecte similare semnificative” și este, în principiu, legală doar cu consimțământul explicit valabil al persoanei (Declarația 2/2019, adoptată la 13 martie 2019, traducere proprie).
- **Spania, hotărârea Curții Constituționale 76/2019:** a anulat dreptul partidelor de a culege opinii politice din surse publice; argument împotriva unei lecturi largi a derogării din Legea 190/2018 (dosarul 05, secțiunile 6.4 și 6.8).
- **Regulamentul (UE, Euratom) 2019/493:** partidele și fundațiile politice europene care profită deliberat de încălcări ale protecției datelor pentru a influența alegerile europene pot fi amendate cu până la 5% din bugetul anual.
- **TTPA, aplicabil din 10 octombrie 2025:** etichetă, notă de transparență și repozitoriu pentru reclama politică; targetare online pe date personale doar cu date colectate direct, consimțământ explicit separat și fără profilare pe date speciale (art. 18; dosarul 05, secțiunea 6.6).
- **Platformele:** Meta a oprit reclamele politice, electorale și pe teme sociale în UE la 6 octombrie 2025, numind noile reguli „inaplicabile” ([anunțul Meta](https://about.fb.com/news/2025/07/ending-political-electoral-and-social-issue-advertising-in-the-eu/)); Google anunțase retragerea la 14 noiembrie 2024, inclusiv pentru YouTube.
- **România:** AEP a anunțat aplicarea TTPA de la 10 octombrie 2025. Pentru proiectul legii de aplicare, AEP încheiase consultarea publică în septembrie 2026; proiectul desemnează AEP, CNA, ANSPDCP și ANCOM și prevede amenzi de până la 6% din venitul sau bugetul anual ori din cifra de afaceri mondială, cu minimul majorat cu 50% în campanie, și 100.000 de lei pe zi pentru refuzul de a opri o reclamă ilegală; la data documentului nu era încă lege ([Newsweek România, 7 septembrie 2026](https://newsweek.ro/politica/amenzi-de-pana-la-6-din-cifra-de-afaceri-pentru-reclamele-politice-ce-pregateste-aep)).

### 6.4 Exportul metodelor: de la SCL la WhatsApp și TikTok

- **SCL în Trinidad și Tobago, Kenya și Nigeria:** secțiunea 3.4.
- **Brazilia, 2018:** Folha de S.Paulo a relatat la 18 octombrie 2018 că firme, între care lanțul de magazine Havan, ar fi plătit contracte de până la 12 milioane de reali pentru trimiterea în masă de mesaje WhatsApp împotriva PT, adică donații corporative nedeclarate, interzise de legea braziliană; Havan a negat ([Congresso em Foco, rezumând Folha](https://congressoemfoco.com.br/eleicoes/em-pratica-ilegal-empresas-bancam-campanha-contra-o-pt-pelo-whatsapp-diz-folha)). Mecanismul nu era psihografic, ci logistic: liste de telefoane, grupuri, mesaje redirecționate.
- **România, 2024:** documentele CSAT desecretizate la 4 decembrie 2024 descriu o rețea de circa 25.000 de conturi TikTok, foarte active în ultimele două săptămâni înainte de vot; potrivit datelor TikTok citate de SRI, contul „bogpr” a plătit circa 381.000 de dolari, între 24 octombrie și 24 noiembrie 2024, utilizatorilor unor conturi care îl promovau pe Călin Georgescu; separat, MAI a identificat peste 100 de influenceri cu peste 8 milioane de urmăritori, finanțați prin platforma FameUp, majoritatea postărilor nefiind marcate ca plătite ([Agerpres](https://agerpres.ro/2024/12/04/declassified-documents-from-csat-romania---target-of-russian-hybrid-actions-geor-gescu-s-campaign---financed---f--1398576)); Curtea Constituțională a anulat alegerile la 6 decembrie 2024. Snoop.ro a relatat, pe baza unei surse care a văzut constatările ANAF, că o campanie cu circa 130 de influenceri organizată prin FameUp, plătită de PNL (1.017.098 de lei achitați firmei Kensington Communication la 6 noiembrie 2024, potrivit Gândul), a pornit ca #echilibrușiseriozitate și a ajuns #echilibrușiverticalitate, în favoarea lui Georgescu; Kensington a confirmat campania pentru PNL, dar a susținut că forma ei a fost modificată de alții și a anunțat o plângere penală, iar liderii PNL nu au comentat ([Snoop.ro, 20 decembrie 2024](https://snoop.ro/anaf-a-descoperit-ca-pnl-a-platit-o-campanie-care-l-a-promovat-masiv-pe-calin-georgescu-pe-tiktok); [Spotmedia](https://spotmedia.ro/stiri/eveniment/snoop-ro-anaf-a-descoperit-ca-pnl-a-platit-o-campanie-care-l-a-promovat-masiv-pe-calin-georgescu-pe-tiktok)).

**Lecția exportului:** ce a circulat în lume nu a fost „psihografia”, ci **neautenticitatea industrializată**: bani nedeclarați, influenceri, conturi coordonate, mesagerie în masă și exploatarea golurilor platformelor. Pe acestea trebuie să le recunoască agentul în 2028 (secțiunea 7.3).

## 7. România 2028: ce se transferă și ce nu

### 7.1 Ce este imposibil sau ilegal

| Practica americană | De ce nu în România | Statut |
| --- | --- | --- |
| Fișier de alegători cu istoric de vot | istoricul individual nu este public; extrasul din Registrul electoral (doar pentru partide) nu îl conține | ⛔ |
| Date de la brokeri atașate alegătorilor | opinia politică dedusă este dată specială (art. 9 GDPR) | ⛔ |
| Scoruri individuale de sprijin și persuadabilitate | profilare pe date speciale fără consimțământ explicit | ⛔ |
| Liste încărcate în platforme, lookalike, retargetare | Meta și Google nu mai difuzează reclame politice în UE; art. 18 TTPA | ⛔ |
| Geofencing la biserici, clinici, secții | locație plus date speciale (religie, sănătate, opinie) | ⛔ |
| SMS, WhatsApp sau apeluri către numere luate de la terți | lipsa consimțământului prealabil (GDPR, ePrivacy) | ⛔ |
| Aplicații care încarcă agenda telefonului | date ale unor terți, fără temei | ⛔ |
| Reclame și influenceri plătiți nedeclarați | TTPA: etichetă, notă de transparență, repozitoriu | ⛔ |
| Căsuțe pre-bifate pentru donații sau abonări | căsuța pre-bifată nu este consimțământ (considerentul 32 GDPR) | ⛔ |
| Demobilizarea țintită | descurajarea votului prin fals sau intimidare | ⛔ |
| Bani sau premii pentru semnături și date | în campanie, orice folos legat de vot intră în zona coruperii alegătorilor | ⛔ |

### 7.2 Stiva legală echivalentă

| Piesa americană | Echivalentul legal în 2028 | Statut | Detalii |
| --- | --- | --- | --- |
| Fișierul de alegători | rezultate și prezență oficiale pe secție (AEP, BEC), străzile arondate secțiilor, recensământul 2021 | ✅ | dosarul 05, secțiunea 6.1 |
| Istoricul de vot | propensiunea pe secție, pe vârstă și sex, din datele de prezență | ✅ | dosarul 05, secțiunea 6.3 |
| Extrasul nominal | doar pentru partide, cu informarea de la art. 14 GDPR, de preferat agregat și apoi șters | ⚠️ | dosarul 05, secțiunea 6.5 |
| Datele comerciale atașate | sondaje la institute (microdate anonimizate), INS, focus-grupuri | ✅ | dosarul 05, secțiunea 5 |
| Scorurile individuale | segmente pe secții: bază, indeciși, adversar; numărul de voturi necesar | ✅ | dosarul 05, secțiunea 6.3 |
| Uplift și testele | experimente pe cartiere sau secții, măsurate pe prezența oficială | ✅ | dosarul 05, secțiunea 7.3 |
| VAN, CRM-ul | CRM pe consimțământ, cu bifă separată pentru opinia politică | ✅ | dosarul 05, secțiunea 6.4 |
| P2P texting | SMS și WhatsApp doar către abonați, cu „STOP” | ✅ | secțiunea 4.9 |
| Aplicațiile prieten-la-prieten | organizare relațională fără colectarea contactelor | ✅ | secțiunea 4.10 |
| Emailul testat A/B | newsletter testat pe lista proprie | ✅ | secțiunea 4.11 |
| „Dark posts” și variantele | conținut organic testat; reclame etichetate unde se mai pot difuza | ⚠️ | dosarul 05, secțiunea 6.6 |
| Geofencing, CTV | prezență fizică în piețe și cartiere; afișaj și presă locală, etichetate | ✅ | secțiunea 4.13 |

### 7.3 Cum detectați și cum vă apărați când adversarul folosește date ilegal

**Semne:**

- mesaje care conțin informații pe care oamenii nu le-au dat (vârstă, cartier, ocupație, teme personale) sau scrisori nominale de la entități care nu sunt partide;
- SMS-uri, mesaje WhatsApp sau apeluri politice către oameni care nu s-au abonat;
- conținut politic sponsorizat pe platformele care nu mai acceptă reclame politice în UE, deghizat în „pagini de știri locale”, „pagini de cartier” sau postări de influenceri;
- concursuri, petiții sau aplicații care cer telefon, CNP sau date din actul de identitate în schimbul unui premiu;
- liste de alegători sau de susținători care circulă pe grupuri; valuri de conturi noi cu mesaje identice.

**Pași (toți ✅):**

1. **Documentați:** captură de ecran cu data, ora, expeditorul și linkul; pentru reclame, intrarea din repozitoriile publice pe care platformele foarte mari sunt obligate să le țină (art. 39 DSA).
2. **Cererea de acces (modelul David Carroll):** în 2017, profesorul american David Carroll a cerut SCL datele despre el; refuzul a dus la notificarea ICO și la condamnarea SCL în 2019 (secțiunea 3.4). În România, cine a primit un mesaj suspect poate cere expeditorului, în baza art. 15 GDPR, ce date are, de unde și cui le-a dat; răspunsul se datorează, în principiu, într-o lună. ANSPDCP a amendat AUR în 2026 cu 5.089 de lei (1.000 de euro) pentru că nu a răspuns unei asemenea cereri, pornite de la o scrisoare electorală personalizată din campania prezidențială din 2025 ([Digi24, 3 februarie 2026](https://www.digi24.ro/stiri/actualitate/partidul-aur-a-fost-amendat-pentru-nerespectarea-gdpr-in-campania-pentru-alegerile-prezidentiale-din-2025-3613903)). Publicarea unui model de cerere este ✅; orchestrarea a mii de cereri ca tactică este ⚠️ (legală, dar poate fi prezentată ca hărțuire).
3. **Sesizați instituția potrivită:** ANSPDCP (date personale); AEP (finanțare, publicitate politică); biroul electoral de circumscripție sau BEC (încălcări în perioada electorală); platforma, prin notificarea prevăzută de DSA; ANCOM, coordonatorul serviciilor digitale, pentru probleme sistemice; CNA (audiovizual); Poliția și Parchetul (corupere, acces ilegal la sisteme, intimidare).
4. **Comunicați** public ce se întâmplă, fără să repetați mesajul fals, și oferiți modelul de cerere de acces.
5. **Apărați-vă propriile date:** autentificare în doi pași, acces minim, jurnal de acces, responsabil cu protecția datelor. Amenda USR (phishing) și scurgerea din aplicația AUR (2023) arată că riscul cel mai probabil este propria bază.
6. **Nu răspundeți cu aceeași monedă:** datele adversarului obținute din scurgeri sau liste circulate sunt ⛔ și pentru voi.

### 7.4 Douăzeci de lecții care se transferă legal

1. Lista proprie, construită pe consimțământ, este activul strategic; începeți-o din 2027.
2. Secția de votare, nu individul, este unitatea de analiză.
3. Datele alocă resurse: unde mergeți, cu cine vorbiți, cât cheltuiți.
4. Testați, nu ghiciți: nici experții nu știu dinainte ce mesaj câștigă.
5. Puneți circa 10% din bugetul de comunicare în teste.
6. O variabilă bună (vârsta, cartierul) aduce cea mai mare parte din câștigul segmentării.
7. Un mesaj general foarte bun bate personalizarea fină.
8. Mobilizarea propriilor susținători rentează mai mult decât persuadarea nehotărâților.
9. Folosiți norme sociale construite pe date agregate reale.
10. Încrederea circulă prin prieteni: organizare relațională, fără colectarea contactelor.
11. Contactul uman (ușa, piața, telefonul voluntarului) rămâne canalul cel mai puternic.
12. Măsurați pe rezultate oficiale (prezența pe secție), nu pe aprecieri.
13. Datele de teren se notează agregat; nominal, doar cu acord.
14. O scurgere de date costă mai mult decât orice câștig de targetare.
15. Cereți furnizorilor teste cu grup de control, sursele datelor și temeiul legal.
16. Nu cumpărați „psihografie”; cumpărați execuție.
17. Fără căsuțe pre-bifate și fără urgențe false.
18. Transparența e avantaj: etichetați tot și publicați politica de date.
19. Monitorizați adversarul în repozitoriile publice de reclame și în datele oficiale.
20. Pregătiți apărarea dinainte: originale verificabile, modele de sesizare, canale de raportare.

## 8. Ce nu am putut verifica

- Bugetul de căutări web al sesiunii s-a epuizat, iar unele pagini (NPR, Bloomberg, Axios, FEC, National Catholic Reporter, Business Insider, The Guardian, câteva site-uri ale firmelor) au blocat accesul automat.
- Verificarea editorială din 10 decembrie 2026 a confirmat din surse primare cifrele ICO, EAC, UpGuard, Channel 4, Tappin, Hewitt, Allcott, Gerber–Green–Larimer, Bond, Matz și Hackenburg și a corectat mai multe formulări (vezi nota din `surse.md`).
- Marcate în text cu [nereverificat]: plățile Cruz și Trump către CA, renunțarea Cruz la psihografie, datele audierilor DCMS, fondatorii Catalist, NGP, VAN, Clarity, L2 și Aristotle, Deep Root (în afară de Alex Lundry), TargetSmart, BlueLabs, HaystaqDNA, cifrele Hawkfish, CatholicVote în Wisconsin, Nigeria, interdicția Twitter (2019) și reluarea X (2023), opțiunile eliminate de Meta (2022), amenda Vizio, procesul colectiv de 725 de milioane, cifrele emailului Obama „I will be outspent”; celelalte șapte categorii Channel 4 nu sunt publice.
- Cunoscute, dar nereverificate în această sesiune: lansarea Custom Audiences (2012) și Lookalike (2013), politicile TikTok și LinkedIn.
- De reverificat înainte de 2028: legea românească de aplicare a TTPA, politicile platformelor și deciziile noi ale ANSPDCP.
