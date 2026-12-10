# Date, sondaje, microtargetare și firmele de date: aprofundare pentru o campanie de primar în România 2028

Acest document este baza de cunoaștere detaliată a agentului specializat în date, sondaje și targetare. Acoperă istoria campaniilor americane conduse de date, cazul Cambridge Analytica în întregime, știința sondajelor, dovezile experimentale despre ce mută de fapt alegătorii și, cel mai important, **stiva de date legală** pe care o poate folosi un candidat la primărie în România în 2028.

Cercetare făcută la 10 decembrie 2026. Unele site-uri oficiale românești (prezenta.roaep.ro, legislatie.just.ro) au blocat accesul automat în timpul cercetării; acolo unde am lucrat din oglinzi sau din presă, spun explicit. Tot ce ține de lege trebuie reverificat în forma consolidată valabilă în 2028.

Etichete folosite:

- Nivel de dovadă: **[dovedit experimental]** (experimente randomizate, replicate), **[consens practicieni]** (practică larg acceptată, fără test riguros), **[anecdotic]** (relatări, memorii, declarații ale actorilor), **[contestat]** (dovezi contradictorii), **[neverificat]** (nu am putut confirma în această cercetare).
- Statut legal în România/UE: ✅ legal și etic · ⚠️ legal dar riscant / zonă gri · ⛔ ilegal (doar ca informație și pentru apărare).

## 1. Ideea centrală: datele alocă resurse, nu „citesc mințile”

O campanie are trei resurse rare: **timpul candidatului, orele voluntarilor și banii**. Datele servesc la a le pune acolo unde produc cele mai multe voturi nete. În practică, o campanie bine condusă cu date răspunde la trei întrebări:

1. **Unde sunt voturile?** (geografie: secții de votare, străzi, blocuri)
2. **Cine poate fi mobilizat și cine poate fi convins?** (segmentare: bază, nehotărâți, adversari)
3. **Ce mesaj și ce canal funcționează?** (testare: sondaje, experimente, A/B)

Diferența fundamentală dintre SUA și România: în SUA există un **fișier public de alegători** cu nume, adresă și istoricul participării la vot (dacă a votat, nu cu cine), plus, în multe state, înregistrarea partizană. Firmele îl îmbogățesc cu date de consum și vând scoruri individuale. **În România acest lucru nu există și nu poate fi construit legal**:

- istoricul individual al participării la vot (cine a votat) nu este public; sistemul SIMPV al AEP îl înregistrează pentru prevenirea votului multiplu, nu pentru campanii;
- nu există înregistrare partizană a alegătorilor;
- extrasul din Registrul electoral pe care îl pot primi partidele conține doar nume, prenume, data nașterii, domiciliul și secția de votare (Legea 208/2015, art. 49 alin. 4, detaliat în secțiunea 6.5);
- opiniile politice sunt date cu caracter special (art. 9 GDPR), iar cumpărarea de profiluri de la brokeri pentru targetare politică nu are temei legal și, online, este interzisă de Regulamentul (UE) 2024/900.

**Consecința practică:** în România, unitatea de targetare este **secția de votare** (între 50 și 2.000 de alegători arondați, conform art. 21 alin. 5 din Legea 208/2015), coborâtă la nivel de stradă și bloc prin delimitarea oficială a secțiilor. Rezultatele și prezența sunt publice pe fiecare secție. La nivel individual, singura sursă curată este **datele primite direct de la oameni, cu consimțământ** (CRM-ul propriu). Aproape tot ce a făcut Obama în 2012 are o versiune legală românească, doar că agregată pe secție, nu pe persoană.

## 2. Istoria campaniilor conduse de date în SUA

### 2.1 Era corespondenței directe: Richard Viguerie

La începutul lui 1965, după înfrângerea lui Barry Goldwater, Richard Viguerie a copiat de mână, din evidențele publice depuse la Grefa Camerei Reprezentanților, numele și adresele a circa 12.500 de donatori care dăduseră campaniei Goldwater peste 50 de dolari și a construit pe ele industria de direct mail conservatoare [anecdotic: relatat de Viguerie și preluat de Wikipedia]. Lecția care a rămas valabilă 60 de ani: **lista este activul strategic**. Cine deține lista de susținători și donatori poate comunica fără intermediari, poate testa mesaje și poate strânge bani. Versiunea românească legală 2028 este lista proprie construită cu consimțământ (secțiunea 6.4), nu o listă copiată sau cumpărată.

### 2.2 Bush 2004: Voter Vault, TargetPoint și microtargetarea

După alegerile din 2000, câștigate la limită, Comitetul Național Republican (RNC) a testat în 2001–2002 tactici de mobilizare și a construit „72-Hour Task Force”, un program de contact față în față făcut de voluntari în ultimele 72 de ore înainte de vot. Datele erau ținute în **Voter Vault**, baza națională de alegători a RNC [consens practicieni].

Pentru campania de realegere din 2004, Alexander Gage (TargetPoint Consulting) a adus din marketingul comercial **microtargetarea**: fișierul de alegători a fost combinat cu date de consum (abonamente, tipuri de mașini, venit estimat) și cu sondaje foarte mari; modele statistice au împărțit alegătorii în zeci de segmente cu probabilități de susținere și teme prioritare. Avantajul cel mai citat: identificarea alegătorilor favorabili republicanilor care trăiau în zone democrate, invizibili pentru targetarea geografică clasică. Mecanismul este descris în *Applebee's America* (Sosnik, Dowd și Fournier, 2006) și în *The Victory Lab* (Sasha Issenberg, 2012). Efectul electoral exact nu a fost măsurat experimental [consens practicieni].

Ce este transferabil în România: logica segmentării și disciplina ultimelor 72 de ore. Ce nu este: combinarea datelor de consum cu listele de alegători (⛔ în UE).

### 2.3 Infrastructura democrată: VAN, VoteBuilder, Catalist, NGP VAN

- **VAN (Voter Activation Network)**, fondată în 2001 de Mark Sullivan: software pentru liste și „turf”-uri (zonele de teren ale voluntarilor).
- **VoteBuilder** (DNC, 2007, sub Howard Dean): fișierul național al democraților, disponibil tuturor candidaților, până la nivel local.
- **Catalist** (2006, Harold Ickes și Laura Quinn): fișier național de alegători pentru organizațiile progresiste, actualizat continuu.
- **NGP VAN** (noiembrie 2010): fuziunea dintre NGP (fondată în 1997; fonduri și conformitate) și VAN.

Lecția instituțională [consens practicieni]: avantajul de date se construiește **între alegeri**, nu în cele 30 de zile de campanie. Pentru 2028, colectarea legală de date (voluntari, abonați, petiții locale, participanți la evenimente) începe în 2026–2027.

### 2.4 Obama 2008: organizare online și scoruri individuale

Campania Obama 2008 a combinat platforma **MyBarackObama.com** (construită de Blue State Digital, cu Chris Hughes coordonând organizarea online) cu targetarea condusă de Ken Strasma (Strategic Telemetry). Fiecare alegător avea două scoruri: probabilitatea de a vota și probabilitatea de a-l susține pe Obama. Scorurile veneau dintr-un volum de sondare fără precedent: în fiecare stat-cheie, 5.000–10.000 de interviuri scurte pe săptămână, plus 1.000 de interviuri lungi; algoritmii legau răspunsurile de până la circa 1.000 de variabile pe alegător (registre electorale, date de consum, contacte anterioare). Scorurile lui Obama se actualizau săptămânal, în timp ce campania McCain își rulase modelul statistic, în majoritatea statelor, o singură dată [verificat: Issenberg, MIT Technology Review, 2012]. Strângerea de fonduri online a fost raportată la circa jumătate de miliard de dolari (Washington Post, noiembrie 2008) [neverificat].

### 2.5 Obama 2012: „Peștera”, Narwhal, Dashboard, Optimizer și experimentele

Cea mai citată operațiune de date din istoria campaniilor. Faptele de mai jos sunt verificate în articolul lui Sasha Issenberg din MIT Technology Review (decembrie 2012), cu excepțiile marcate:

- **Echipa:** Dan Wagner, director de analiză din iunie 2011, conducea un departament de 54 de oameni instalat într-o cameră fără ferestre poreclită „the Cave” (Peștera).
- **Modelele:** pe lângă scorurile de susținere și de participare moștenite din 2008, campania avea **scoruri de persuasiune**: pe o scară de la 0 la 10, probabilitatea ca un alegător să se mute spre Obama după o conversație cu un voluntar.
- **Experimentele:** campania a lucrat cu Analyst Institute, consorțiu fondat la Washington în 2006, sub conducerea AFL-CIO. „Experiment-informed programs” atribuiau aleatoriu alegătorilor secvențe de mesaje (de exemplu, scrisori despre sănătate sau despre Medicare după alegerea lui Paul Ryan) și măsurau cine se mută. În februarie 2012, voluntarii au încercat 500.000 de conversații de persuasiune, urmate de sondarea unor alegători aleși aleatoriu, ca să se vadă efectul; din acest experiment a rezultat scorul de persuasiune.
- **Infrastructura de sondare:** după 2008, DNC a instalat un sistem de apelare Siemens capabil de 1,2 milioane de apeluri pe zi, folosit pentru sondarea alegătorilor.
- **Narwhal:** proiectul care a legat bazele de date separate (email, donații, voluntariat, teren), astfel încât mesajele să țină cont de istoricul fiecărui susținător; manager de produs: Carol Davidsen.
- **Dashboard:** platforma web care transforma voluntariatul într-un joc cu clasamente; **Airwolf** potrivea listele de cereri de vot prin corespondență cu listele de email, ca organizatorii să urmărească buletinele nereturnate.
- **Optimizer (cumpărarea de TV):** ziua era împărțită în 96 de sferturi de oră, iar intervalele de pe 60 de canale erau ordonate după numărul de alegători persuadabili per dolar. Printr-un contract de 350.000 de dolari, Rentrak a potrivit alegătorii persuadabili cu fișierele de facturare ale operatorilor de cablu, folosind identificatori mascați de gospodărie, pentru datele de vizionare din decodoare.
- **Simulările:** campania rula alegerile de 66.000 de ori în fiecare noapte (Michael Scherer, Time, noiembrie 2012) [neverificat]. Rayid Ghani a fost „chief scientist” al campaniei.
- **Email și fonduri:** circa 690 de milioane de dolari strânși online, cei mai mulți prin email, cu teste A/B sistematice pe subiectele mesajelor; subiectul „I will be outspent” a adus circa 2,6 milioane de dolari (Joshua Green, Bloomberg Businessweek, noiembrie 2012) [neverificat].
- **Facebook „targeted sharing”:** aplicația campaniei le arăta susținătorilor care dintre prietenii lor erau cei mai persuadabili sau trebuiau mobilizați, iar susținătorii le trimiteau ei înșiși mesajele. Funcționa prin aceeași interfață de „permisiuni ale prietenilor” pe care avea să o exploateze Kogan. În martie 2018, Carol Davidsen ar fi scris public că Facebook a fost surprins că echipa a putut „suck out the whole social graph” (extrage întregul graf social), dar nu a oprit-o [neverificat]. Diferența față de Cambridge Analytica era de consimțământ și transparență, nu de tehnologie. Facebook a închis accesul la datele prietenilor odată cu versiunea 2.0 a API-ului (anunțată în 2014, aplicată pe deplin în 2015).

Transferabil legal în 2028: **experimentele randomizate** (pe străzi și blocuri), **un singur CRM** pentru voluntari, donatori și abonați, **testarea A/B**, **alocarea media după costul per alegător-țintă** (agregat: ce radio sau ce publicație locală ajunge în ce cartier). Netransferabil: scorurile individuale pe date neconsimțite și extragerea datelor prietenilor.

### 2.6 Când modelul eșuează: ORCA (Romney 2012) și Ada (Clinton 2016)

- **ORCA:** aplicația campaniei Romney pentru ziua votului trebuia să permită zecilor de mii de voluntari din secții (circa 37.000, conform presei) să raporteze cine a votat, ca să se redirecționeze mobilizarea. A cedat în ziua alegerilor: probleme de autentificare și de capacitate, fără test real înainte, iar valul de trafic a fost confundat la un moment dat cu un atac de tip „denial of service” [anecdotic: presă, rezumată de Wikipedia].
- **Ada:** algoritmul echipei de analiză a lui Hillary Clinton (Elan Kriegel) rula, potrivit Washington Post, circa 400.000 de simulări pe zi și ghida alocarea resurselor [neverificat]; campania a investit puțin în Michigan și Wisconsin, state pierdute la limită [anecdotic: raportat de presă].

Lecții [consens practicieni]: (1) nicio tehnologie nou-nouță în ziua votului; (2) un model este la fel de bun ca ipotezele sale despre cine va vota; (3) rapoartele din teren și datele „moi” trebuie să poată contrazice modelul.

### 2.7 Trump 2016: Project Alamo și industrializarea testării

- **Oamenii și banii:** Brad Parscale (firma Giles-Parscale, San Antonio), numit director de media digitală în iunie 2016; firma a încasat circa 94 de milioane de dolari pe parcursul ciclului electoral, mare parte transferați mai departe în publicitate [verificat: Wikipedia, pagina Brad Parscale].
- **Datele:** „Project Alamo” era baza de date care alimenta reclamele sociale, construită peste datele RNC (în care republicanii investiseră masiv după analiza autocritică din 2013).
- **Tehnica:** încărcarea listelor în Facebook (Custom Audiences, potrivire după email/telefon), extinderea cu Lookalike Audiences (oameni asemănători celor din listă) și testarea a zeci de mii de variante de reclame (culori, fețe, sloganuri). Parscale a declarat la CBS (60 Minutes, 8 octombrie 2017) că într-o zi obișnuită rulau 50.000–60.000 de variante de reclame [anecdotic: autodeclarat]; cifra de 175.000 de variante în ziua celei de-a treia dezbateri, atribuită revistei Wired, este [neverificat].
- **„Embeds”:** angajați Facebook, Google și Twitter au lucrat în echipa campaniei ca să o ajute să folosească la maximum platformele [verificat: Wikipedia]; fenomenul a fost analizat de Daniel Kreiss și Shannon McGregor (2018).
- **Strângerea de fonduri:** Facebook a fost în primul rând o mașină de fonduri mici. Parscale, la CBS, în 2017: „I understood early that Facebook was how Donald Trump was going to win.”
- **Partea întunecată (⛔, doar ca informație):** Bloomberg Businessweek (Joshua Green și Sasha Issenberg, 27 octombrie 2016) a citat un oficial anonim al campaniei: „We have three major voter suppression operations under way”. Ținte: liberali albi, femei tinere și afro-americani, cu „dark posts” (postări vizibile doar publicului țintit), de exemplu o animație cu remarca din 1996 a lui Hillary Clinton despre „super predators”, trimisă alegătorilor de culoare [verificat: Wikipedia, care rezumă articolul]. Pe 28 septembrie 2020, Channel 4 News a relatat că baza de date a campaniei din 2016, cu date despre aproape 200 de milioane de alegători, încadrase 3,5 milioane de afro-americani în categoria „Deterrence” (descurajare) [anecdotic: investigație jurnalistică].
- **Evaluarea Facebook:** Andrew Bosworth, director la Facebook, ar fi scris într-un memoriu intern publicat de New York Times în ianuarie 2020 că Trump a rulat „the single best digital ad campaign I've ever seen from any advertiser” [neverificat].
- **Cambridge Analytica în campania Trump:** potrivit New York Times (martie 2017), directorii CA au recunoscut că firma „never used psychographics in the Trump campaign”, iar consilierii lui Trump i-au descris rolul drept „modest” [verificat: Wikipedia, pagina Cambridge Analytica].

Transferabil în 2028: **testarea sistematică a creativelor** (pe canalele proprii și în sondaje) și **viteza de iterație**. Dispărut în UE: Meta și Google nu mai vând reclame politice din octombrie 2025 (secțiunea 6.6), iar targetarea pe liste încărcate cere consimțământ explicit separat.

### 2.8 Data Trust, i360 și brokerii de date

- **Data Trust** (republicanii, 2011) și **i360** (rețeaua Koch) sunt companii private care întrețin fișiere de alegători îmbogățite și le pun la dispoziția campaniilor aliate [consens practicieni; detaliile corporative nu au fost reverificate aici].
- **Brokerii de date** (Acxiom, Experian), plus furnizorii specializați pe politic (L2, TargetSmart, Aristotle), combină fișierul public de alegători cu date comerciale (achiziții, abonamente, venit estimat, proprietăți, vehicule) și vând liste și scoruri modelate.

### 2.9 De ce modelul american nu este legal și nici posibil în UE

| Element american | Situația în România/UE 2028 | Statut |
| --- | --- | --- |
| Fișier public de alegători cu istoric de vot | Nu există; cine a votat nu este public | ⛔ dacă este obținut ilegal |
| Înregistrare partizană | Nu există | Nu se aplică |
| Îmbogățire cu date de consum de la brokeri | Lipsă de temei legal, lipsă de transparență (art. 5, 6, 14 GDPR) | ⛔ |
| Scoruri de opinie politică pe persoană | Date cu caracter special (art. 9 GDPR), inclusiv cele deduse | ⛔ fără consimțământ explicit |
| Încărcarea listelor în platforme pentru targetare | Online: interzisă fără consimțământ explicit separat (Regulamentul 2024/900, art. 18); Meta și Google nu mai acceptă reclame politice în UE | ⛔ / indisponibil |
| Rezultate și prezență pe secție | Publice și gratuite | ✅ |
| Liste proprii cu consimțământ | Permise, cu obligațiile GDPR | ✅ |

Comitetul European pentru Protecția Datelor (CEPD/EDPB), în Declarația 2/2019 din 13 martie 2019, spune explicit: „Crearea de profiluri legată de mesageria cu țintă precisă a campaniei poate cauza, în anumite circumstanțe, «efecte la fel de semnificative» și, în principiu, poate fi legală numai cu consimțământul explicit și valabil al persoanei vizate.”

## 3. Cambridge Analytica, SCL și AggregateIQ: cazul complet

Cazul este important pentru 2028 din trei motive: arată cum arată o operațiune ilegală de date, de ce a fost prinsă și cât de mult din „magia” promisă era marketing.

### 3.1 Cercetarea academică de la care a pornit totul

- La Centrul de Psihometrie al Universității Cambridge, David Stillwell a creat aplicația **myPersonality** (2007), prin care milioane de utilizatori Facebook și-au făcut teste de personalitate, iar o parte au acceptat ca datele lor Facebook să fie folosite în cercetare.
- Testul măsura modelul celor cinci mari factori de personalitate (**Big Five**, acronimul **OCEAN**): deschidere spre experiență (Openness), conștiinciozitate (Conscientiousness), extraversiune (Extraversion), agreabilitate (Agreeableness) și nevrotism (Neuroticism). „Psihografia” vândută ulterior de Cambridge Analytica însemna, în esență, scoruri OCEAN estimate din urme digitale și mesaje adaptate lor; în prezentările din 2016, Alexander Nix dădea ca exemplu mesaje despre amenințare și protecție pentru publicul cu nevrotism ridicat [anecdotic: material de prezentare al firmei].
- **Kosinski, Stillwell și Graepel, PNAS 2013**, „Private traits and attributes are predictable from digital records of human behavior”: pe 58.466 de voluntari americani, aprecierile („like”-urile) au prezis orientarea sexuală a bărbaților în 88% din cazuri, apartenența etnică (afro-americani versus caucazieni) în 95% și preferința democrat versus republican în 85%. Autorii au avertizat chiar în articol asupra riscului pentru viața privată.
- **Youyou, Kosinski și Stillwell, PNAS 2015**: cu 10 aprecieri, modelul judeca personalitatea mai bine decât un coleg de muncă; cu 70, mai bine decât un prieten; cu 150, mai bine decât un membru al familiei; cu 300, mai bine decât soțul sau soția.
- **Matz, Kosinski, Nave și Stillwell, PNAS 2017**: reclame comerciale potrivite cu personalitatea (de exemplu extrovertit versus introvertit), livrate către circa 3,5 milioane de oameni, au produs până la 40% mai multe clicuri și până la 50% mai multe achiziții. **Critică:** Eckles, Gordon și Johnson (PNAS 2018) au arătat că designul nu era randomizat la nivel individual, iar algoritmul de livrare al Facebook putea produce singur diferențele [contestat].

### 3.2 Kogan, aplicația și cele 87 de milioane de profiluri

- Aleksandr Kogan, psiholog la Cambridge, a construit prin firma sa Global Science Research aplicația-chestionar **„thisisyourdigitallife”** (2013–2014). Circa 270.000 de oameni au completat-o (Zuckerberg a spus în Congres circa 300.000), plătiți pentru un test de personalitate.
- Prin interfața Facebook de atunci, aplicația a colectat și datele **prietenilor** respondenților, fără știrea lor. Primele relatări au vorbit de 50 de milioane de profiluri; Facebook a estimat ulterior până la **87 de milioane**, din care 70,6 milioane în SUA.
- Datele au ajuns la SCL/Cambridge Analytica. Cambridge Analytica fusese înființată în 2013 ca subsidiară a SCL Group, cu cel puțin 15 milioane de dolari investiți de Robert Mercer (New York Times); Steve Bannon a fost investitor și vicepreședinte.
- The Guardian (Harry Davies, 11 decembrie 2015) a relatat primul colectarea și legătura cu campania lui Ted Cruz. Facebook a cerut ștergerea datelor, fără audit real.

### 3.3 Dezvăluirea din 2018 și consecințele

- **17 martie 2018:** The Observer/The Guardian (Carole Cadwalladr, care lucrase circa un an cu sursa) și The New York Times publică simultan mărturia lui Christopher Wylie, fost director de cercetare la CA.
- **19 martie 2018:** Channel 4 News difuzează investigația cu cameră ascunsă începută în noiembrie 2017: Alexander Nix vorbește despre capcane cu femei, înscenări de mită și prostituate pentru „cercetarea opoziției” și pretinde că firma a condus toată campania digitală a lui Trump. Nix a spus ulterior că a „întreținut scenarii ipotetice ridicole”, iar firma că filmarea a fost editată tendențios.
- **10–11 aprilie 2018:** Mark Zuckerberg depune mărturie în Congres: „It was my mistake, and I'm sorry.”
- **1 mai 2018:** Cambridge Analytica și SCL intră în insolvență și își închid activitatea.
- **Sancțiuni și urmări:**
  - Autoritatea britanică ICO a amendat Facebook cu **500.000 de lire**, maximul permis de legea dinainte de GDPR (anunț în iulie 2018; Facebook a acceptat plata în octombrie 2019).
  - **FTC (SUA), iulie 2019:** penalitate de **5 miliarde de dolari** pentru Facebook (vot 3–2); separat, SEC: 100 de milioane de dolari.
  - **FTC, decembrie 2019:** decizie că CA a folosit practici înșelătoare; acordurile cu Nix și Kogan (anunțate în iulie 2019) le restricționează activitatea viitoare și îi obligă să șteargă datele.
  - **Decembrie 2022:** Meta acceptă 725 de milioane de dolari pentru a închide procesul colectiv privat.
  - Alexander Nix a acceptat descalificarea ca director de companie în Regatul Unit pentru 7 ani, printr-un angajament față de Insolvency Service, în vigoare din 5 octombrie 2020.
- **Concluziile finale ICO (octombrie 2020):** CA nu a fost implicată în referendumul Brexit „dincolo de unele întrebări inițiale”, iar metodele SCL/CA erau în principal tehnici de prelucrare cunoscute, cu tehnologie disponibilă comercial; capacitățile au fost exagerate în materialele de marketing [parafrazare a scrisorii ICO; confirmat parțial].

### 3.4 Funcționează targetarea psihografică? Ce spun dovezile

- **Campania Cruz:** un consilier a declarat că modelele psihografice ale CA au eșuat în identificarea susținătorilor probabili; campania a renunțat la ele [anecdotic].
- **Campania Trump:** CA nu a folosit psihografie (NYT, martie 2017); Parscale a negat orice contribuție semnificativă a CA [anecdotic].
- **Eitan Hersh** (mărturie în Senatul SUA, mai 2018; autorul cărții *Hacking the Electorate*, 2015): corelațiile dintre aprecieri și trăsături de personalitate sunt slabe, deci profilurile psihologice individuale sunt imprecise [contestat de Wylie].
- **Zarouali, Dobber, De Pauw și de Vreese** (*Communication Research*): reclame politice adaptate extroversiei au avut un efect persuasiv mai mare în condiții experimentale [dovedit experimental, efect mic, context de laborator].
- **Hackenburg și Margetts** (PNAS 2024): mesaje politice microtargetate generate cu modele de limbaj nu au fost semnificativ mai persuasive decât mesajele generice bine scrise [dovedit experimental].
- **Coppock, Hill și Vavreck** (Science Advances 2020): în 59 de experimente cu reclame politice, efectele au fost mici și relativ similare indiferent de context, mesaj, emițător sau receptor [dovedit experimental].

**Concluzie de lucru [consens practicieni, susținut experimental]:** psihografia ca „armă de control al minții” este în mare parte mit de marketing [contestat]. Ce a contat cu adevărat în 2016: accesul la date, volumul uriaș de reclame testate, instrumentele platformelor, strângerea de fonduri și mobilizarea. Efectele mici pot decide totuși alegeri strânse, iar în alegerile locale românești se câștigă adesea la diferențe de câteva zeci sau sute de voturi.

### 3.5 SCL în alte țări și AggregateIQ

- **SCL (fondată de Nigel Oakes în anii '90; SCL Group din 2005)** a declarat lucrări electorale în multe țări. Cazuri raportate: Trinidad și Tobago 2010 (campania pentru tineri „Do So”, descrisă în documentarul *The Great Hack* ca strategie de demobilizare a unei părți a electoratului ⛔), Kenya 2013 și 2017 (campaniile lui Uhuru Kenyatta; firma a pretins că a sondat 47.000 de kenyeni în 2013), Nigeria 2015 (alegerile prezidențiale; afirmația lui Wylie, în Parlamentul britanic, că s-au folosit materiale obținute prin piratare este [neverificat] aici și nedovedită juridic) [anecdotic/contestat].
- **România pe lista firmei:** în 2018, directorii CA au declarat că firma lucrase în peste 200 de alegeri din lume, iar lista de țări prezentată includea România [anecdotic: pretenție comercială a firmei, preluată de Wikipedia; nu am găsit detalii verificabile despre ce campanie ar fi fost]. Lecția: o firmă care se laudă cu „operațiuni” în alte țări îți poate vinde și riscuri penale.
- **AggregateIQ (AIQ, Victoria, Canada):** a primit circa 3,5 milioane de lire de la patru grupuri pro-Brexit (Vote Leave, BeLeave, Veterans for Britain, DUP). AIQ construise anterior platforma Ripon pentru campania Cruz, în colaborare cu CA. Pe 20 septembrie 2018, AIQ a devenit prima companie căreia ICO i-a trimis o notificare formală de conformare pentru încălcarea GDPR. Raportul comun al comisarilor canadieni pentru viața privată (noiembrie 2019) a constatat că AIQ a folosit datele alegătorilor britanici dincolo de scopurile consimțite.
- **Vote Leave:** pe 17 iulie 2018, Comisia Electorală britanică a amendat Vote Leave cu 61.000 de lire și a sesizat poliția pentru încălcarea regulilor de cheltuieli electorale; Vote Leave și-a retras contestația în martie 2019 [verificat: Wikipedia]. Mecanismul invocat a fost o donație de circa 675.000 de lire către BeLeave, plătită direct către AIQ [neverificat]. Dominic Cummings a scris că Vote Leave și-a cheltuit circa 98% din bugetul de marketing pe digital și a strâns date printr-un concurs cu premiu de 50 de milioane de lire la Euro 2016 [neverificat; autodeclarat].

### 3.6 Lecții pentru 2028

1. **Riscul de date poate încheia o campanie:** scandal, anchete, amenzi, dosare penale. Orice furnizor de „baze de date cu alegători” trebuie verificat: de unde provin datele, ce temei legal are, ce informare s-a făcut.
2. **Valoarea reală vine din testare, volum și mobilizare**, nu din profiluri psihologice secrete.
3. **Datele proprii consimțite și datele publice agregate pe secție** acoperă cea mai mare parte din valoarea utilă într-o cursă pentru primărie.
4. **Transparența este o armă:** dacă un adversar folosește date ilegale, sesizarea ANSPDCP și informarea publică pot întoarce povestea împotriva lui (secțiunea 8).

## 4. Ce mută de fapt alegătorii: dovezile experimentale

Cea mai solidă literatură despre campanii provine din experimente de teren randomizate în SUA și Europa de Vest. Nu am găsit experimente publicate pe prezența la vot în alegeri locale din România, așa că efectele de mai jos trebuie tratate ca ipoteze de testat local.

- **Gerber și Green, New Haven 1998:** primul mare experiment de teren modern; contactul față în față a crescut participarea mult mai mult decât telefonul sau corespondența [dovedit experimental]. Sinteza a peste 20 de ani de experimente este cartea *Get Out the Vote* (Green și Gerber, ediția a 4-a, 2019).
- **Regula generală [dovedit experimental]:** cu cât contactul este mai **personal și interactiv** (vizită la ușă, apel făcut de un voluntar care conversează), cu atât efectul asupra prezenței e mai mare; contactele impersonale (apeluri automate, emailuri în masă, fluturași lăsați fără conversație) au efecte apropiate de zero.
- **Presiunea socială:** Gerber, Green și Larimer (American Political Science Review, 2008), pe circa 180.000 de gospodării din Michigan: scrisoarea „Vecinii” (care arăta cine a votat în cartier) a ridicat participarea de la 29,7% la 37,8% (+8,1 puncte) [dovedit experimental]. În România, varianta cu dezvăluirea participării vecinilor este imposibilă legal (datele nu sunt publice) și ar fi ⛔; varianta legală este norma socială agregată („în cartierul tău, la ultimele alegeri locale au votat X%”) ✅.
- **Planul de vot:** Nickerson și Rogers (Psychological Science, 2010): apelurile care îi întrebau pe oameni când, de unde și cum vor merge la vot au crescut participarea, mai ales în gospodăriile cu un singur alegător [dovedit experimental].
- **Persuasiunea în alegerile generale:** Kalla și Broockman (American Political Science Review, 2018), 49 de experimente (meta-analiza a 40 de experimente existente plus 9 experimente proprii): „the best estimate of the effects of campaign contact and advertising on Americans' candidates choices in general elections is zero”. Potrivit rezumatului, efectele persuasive apar doar în două situații rare: (1) când un candidat adoptă poziții neobișnuit de nepopulare, iar campania investește neobișnuit de mult în identificarea alegătorilor persuadabili; (2) când contactul are loc cu mult înainte de ziua votului și efectul se măsoară imediat, dar această persuasiune timpurie se stinge [dovedit experimental]. Autorii discută și efecte mai mari în alegerile primare și la referendumuri, unde lipsește reperul partizan [neverificat aici în textul integral]. Implicație pentru primării: alegerile locale românești sunt mai puțin partizane și mai personale, deci persuasiunea poate conta mai mult decât în alegerile prezidențiale americane, dar acest lucru trebuie testat.
- **Conversația profundă („deep canvassing”):** Broockman și Kalla (Science, 2016): conversații de circa 10 minute, nejudecătoare, bazate pe schimb de experiențe, au redus prejudecățile, cu efect persistent la trei luni [dovedit experimental].
- **Mesajul social pe Facebook:** Bond și colaboratorii (Nature, 2012), experiment pe 61 de milioane de utilizatori: mesajul „Am votat” cu fețele prietenilor a adus, după estimarea autorilor, circa 340.000 de voturi suplimentare, majoritatea prin contagiune socială [dovedit experimental].

**Implicații pentru 2028:** (1) mobilizarea susținătorilor identificați rentează de regulă mai bine pe oră de voluntar decât persuasiunea generală, mai ales unde prezența e scăzută; (2) persuasiunea se face **aproape de vot**, pentru că efectele se sting; (3) măsurați **conversațiile**, nu materialele distribuite; (4) orice tactică „dovedită în SUA” se testează local înainte de extindere (secțiunea 7.3).

## 5. Sondaje și cercetare de opinie

### 5.1 Instrumentele și momentul fiecăruia

- **Benchmark (sondajul de referință):** lung (15–25 de minute), la 9–12 luni înainte de vot: notorietate, imagine, teme prioritare, intenție de vot, profilul nehotărâților, primele mesaje. Pe el se construiește strategia ✅.
- **Brushfire (sondaj de etapă):** mai scurt, la mijlocul pre-campaniei; arată dacă mesajele au mutat ceva ✅.
- **Tracking (urmărire):** eșantioane mici zilnice, cumulate pe 3–5 zile, în ultimele 3–4 săptămâni; justificat în municipii mari și în București ✅.
- **Focus grupuri:** 6–8 participanți dintr-un segment precis (de exemplu, femei nehotărâte de 35–55 de ani dintr-un cartier), 90–120 de minute, moderator cu ghid scris. Servesc la limbaj, percepții, reacții la vizualuri, nu la cifre. Organizați 2–4 grupuri pe segmente diferite ✅ (cu consimțământ pentru înregistrare).
- **Dial testing:** participanții își mișcă în timp real un buton sau un cursor în timp ce urmăresc un clip sau un discurs; varianta ieftină este un cursor într-un chestionar online ✅.
- **Experimente de mesaj în sondaj (split-sample):** respondenții sunt împărțiți aleatoriu să citească mesajul A, mesajul B sau nimic (grup de control), apoi se măsoară intenția de vot sau imaginea. Pentru efecte moderate sunt necesari cel puțin circa 300 de respondenți pe variantă ✅.
- **Conjoint:** respondenții aleg între profiluri de candidați sau de programe care variază aleatoriu pe atribute (profesie, vârstă, partid sau independent, prioritate: trafic, parcuri, școli; stil: manager sau activist). Analiza estimează efectul mediu al fiecărui atribut (Hainmueller, Hopkins și Yamamoto, Political Analysis, 2014) ✅.
- **MaxDiff (best-worst scaling):** din liste de 12–15 probleme locale, respondenții aleg repetat cea mai importantă și cea mai puțin importantă; produce o ierarhie mult mai curată decât întrebarea „cât de important este X?” ✅.

### 5.2 Eșantionare, moduri de culegere, ponderare

**Moduri:**

- **CATI** (interviu telefonic asistat de calculator): rapid, mediu ca preț; în România se lucrează mult pe mobil. Riscuri: rata de răspuns scăzută, subreprezentarea celor greu de contactat.
- **CAWI** (chestionar online, de obicei pe panel): ieftin și rapid; acoperire slabă pentru vârstnici și mediul rural; panelurile trebuie ponderate agresiv.
- **Față în față** (CAPI/PAPI, cu itinerar aleator): cea mai bună acoperire în comune și pentru vârstnici; cel mai scump și mai lent.
- **Mixt:** combinarea modurilor reduce erorile de acoperire; trebuie controlat efectul modului asupra răspunsurilor.

**Ponderarea:** eșantionul se ajustează la structura reală a populației după vârstă × sex, educație, mediu (urban/rural) și zonă (cartier sau sat). Pentru alegerile locale, ținta corectă nu este populația, ci **electoratul probabil**: folosiți structura pe vârstă și sex a celor care au votat efectiv la ultimele locale, disponibilă din datele AEP pe secții (secțiunea 6.1). Ponderarea după votul declarat la alegerile trecute ajută, dar oamenii își amintesc greșit sau declară greșit votul trecut.

**Marja de eroare** (nivel de încredere 95%, proporție de 50%, cazul cel mai defavorabil): marja = 1,96 × √(p × (1 − p) / n). Efectul de design (deff) apare din ponderare și grupare; un deff de 1,5 este realist și înmulțește marja cu √1,5 ≈ 1,22.

| Eșantion (n) | Marjă teoretică | Marjă cu deff 1,5 | Utilizare tipică |
| --- | --- | --- | --- |
| 300 | ±5,7 puncte | ±6,9 puncte | comună, orientativ |
| 400 | ±4,9 puncte | ±6,0 puncte | comună mare, oraș mic |
| 500 | ±4,4 puncte | ±5,4 puncte | oraș |
| 600 | ±4,0 puncte | ±4,9 puncte | oraș, municipiu mic |
| 800 | ±3,5 puncte | ±4,2 puncte | municipiu |
| 1.000 | ±3,1 puncte | ±3,8 puncte | municipiu mare, sector |
| 1.500 | ±2,5 puncte | ±3,1 puncte | București, analiză pe subgrupuri |

Trei capcane frecvente:

1. **Marja pentru diferența dintre doi candidați este aproape dublă.** La n = 600, cu 40% versus 35%, marja pentru avansul de 5 puncte este ±6,9 puncte (1,96 × √((0,40 + 0,35 − 0,05²) / 600)); avansul nu este semnificativ statistic.
2. **Subgrupurile au marje mari:** 150 de tineri dintr-un eșantion de 600 dau ±8,0 puncte.
3. **În comunele mici se aplică corecția de populație finită:** la 2.000 de alegători și n = 400, marja scade de la ±4,9 la ±4,4 puncte (factor √((N − n) / (N − 1))).

Mărimea necesară pentru o marjă dorită E: n ≈ 0,96 / E² (E = 0,05 dă 384; E = 0,04 dă 600; E = 0,03 dă circa 1.067).

**Marja de eroare acoperă doar eroarea de eșantionare.** Erorile de acoperire, de non-răspuns, de formulare și de estimare a prezenței sunt de obicei mai mari și nu apar în cifra publicată [consens practicieni]. Abordarea „total survey error” (Weisberg, 2005) le tratează împreună.

### 5.3 Cine va vota: filtrul de alegători probabili

Oamenii își supraestimează sistematic intenția de a vota. Filtre uzuale [consens practicieni]:

- certitudinea de a vota pe o scară de la 1 la 10 (de regulă se păstrează doar 9–10 sau 10);
- participarea declarată la ultimele alegeri locale și la ultimele prezidențiale;
- cunoașterea secției de votare;
- indicele Perry-Gallup (un set de circa 7 întrebări despre interes, cunoștințe și comportament trecut) sau o variantă scurtă a lui.

Calibrați filtrul pe prezența reală: dacă la localele din 2024 a votat circa 45% în orașul vostru, iar 75% din eșantion spune „sigur votez”, filtrul e prea larg. Construiți **scenarii de prezență** (scăzută, medie, ridicată) și vedeți cum se schimbă clasamentul; lecția din 2025 (secțiunea 5.6) este că o creștere bruscă a prezenței schimbă compoziția electoratului.

### 5.4 MRP: estimări pe cartiere dintr-un singur sondaj

MRP (regresie multinivel cu post-stratificare, Gelman și Little, 1997) estimează opinia pentru zone mici combinând un sondaj mare cu un model statistic și cu structura demografică a fiecărei zone. YouGov a folosit metoda la alegerile britanice din 2017 și a anticipat corect un parlament fără majoritate. Pentru o campanie de primar:

- are sens în București, în sectoare și în municipii mari (cel puțin 1.000–2.000 de interviuri);
- cadrul de post-stratificare poate fi chiar structura pe vârstă și sex a votanților de pe fiecare secție (date AEP), plus rezultatele anterioare pe secție ca predictori;
- produce o hartă a susținerii pe secții, mult mai utilă decât un singur procent pe oraș ✅.

### 5.5 Sondaje interne, sondaje publicate și „push poll”

- **Interne:** pentru decizii; trebuie să spună adevărul, inclusiv vești proaste. Cereți întotdeauna datele brute (CSV sau SPSS), tabelele încrucișate, chestionarul complet și raportul metodologic ✅.
- **Publicate:** sunt instrumente de comunicare. Campaniile le publică selectiv pe cele favorabile. Legea cere dezvăluirea institutului, metodologiei, eșantionului, marjei și a celui care a comandat și a plătit (secțiunea 5.9) ✅.
- **„Push poll” ⛔:** propagandă negativă deghizată în sondaj („Ați vota cu X dacă ați afla că…?”), trimisă către mii de oameni pentru a răspândi o insinuare. Exemplul clasic raportat: primarele din Carolina de Sud din 2000, cu apeluri care insinuau că John McCain ar fi avut un copil nelegitim [anecdotic]. În România, practica nu este un sondaj în sensul legii, ci propagandă; poate atrage răspundere pentru defăimare, încălcări GDPR (apeluri către numere fără temei legal) și, dacă afirmațiile sunt false, intră în zona dezinformării. **Apărare:** cereți martorilor să noteze data, numărul apelant, întrebările; sesizați AEP/BEC și ANSPDCP; expuneți public tactica.

### 5.6 Eșecuri de sondare și ce ne învață

- **SUA 2016:** sondajele naționale au fost destul de apropiate de votul popular, dar sondajele din statele din Midwest l-au subestimat pe Trump. Raportul AAPOR (2017) a identificat decizia târzie a nehotărâților în favoarea lui Trump și lipsa ponderării după educație (absolvenții de facultate erau suprareprezentați).
- **SUA 2020:** grupul de lucru AAPOR a constatat cea mai mare eroare din ultimii 40 de ani pentru votul popular național.
- **România, primul tur prezidențial, 24 noiembrie 2024 (anulat ulterior de CCR, Hotărârea nr. 32 din 6 decembrie 2024):** toate sondajele finale l-au subestimat masiv pe Călin Georgescu. Cel mai mare scor dintr-un sondaj final a fost 10,6% (Verifield pentru USR, teren 20–21 noiembrie); AtlasIntel avea 8,1% (20–22 noiembrie), INSOMAR 6,8% (14–20 noiembrie), iar INSCOP 5,4% (7–12 noiembrie) și BCS 5,8% (7–10 noiembrie), ultimele două cu teren mai timpuriu. Rezultatul: Georgescu 22,94%, Lasconi 19,17%, Ciolacu 19,14%, Simion 13,86%. Majoritatea sondajelor îl aveau pe Ciolacu pe primul loc. Explicațiile plauzibile: creștere târzie alimentată de o campanie TikTok coordonată, vot „ascuns” și moduri de culegere care ratează segmentele puțin implicate civic [consens practicieni, cauzele exacte contestate].
- **România, prezidențiale 2025:** în primul tur (4 mai), ultimele sondaje îl dădeau pe George Simion la 29–34% (AtlasIntel 31%, Sociopol 34%, MKOR 33,1%, FlashData 29%); rezultatul a fost 40,96%. În turul doi (18 mai), sondajele finale s-au împărțit: AtlasIntel (13–15 mai) Dan 48,7% – Simion 47,8%; IRSOP (10–13 mai) Dan 52% – Simion 48%; Sociopol Simion 53% – Dan 47%; CURS (8–11 mai) Simion 52% – Dan 48%; un sondaj Verifield cu teren mai timpuriu (6 mai) îl dădea pe Simion la 54,8%. Rezultatul: Nicușor Dan 53,60% (6.168.642 de voturi), Simion 46,40% (5.339.053), cu prezența crescută de la 53,21% la 64,72%. Lecția: când prezența crește cu peste 11 puncte în două săptămâni, modelele de alegători probabili construite pe comportamentul trecut cedează.
- **București, alegeri parțiale pentru primarul general, 7 decembrie 2025:** Ciprian Ciucu (PNL) 36,16%, Anca Alexandrescu (AUR–PNȚCD) 21,94%, Daniel Băluță (PSD) 20,51%, Cătălin Drulă (USR) 13,90%, Ana Ciceală (SENS) 5,85%; prezență 32,64% din 1.807.213 alegători înscriși (589.919 voturi). Nu am putut verifica în această cercetare cât de aproape au fost sondajele publicate. Cifra de prezență este însă esențială: o alegere locală cu o treime din alegători înseamnă că **mobilizarea propriei baze decide**.

### 5.7 Institutele românești de sondare

| Institut | Ce trebuie știut | Notă de performanță din datele verificate |
| --- | --- | --- |
| INSCOP Research | barometre regulate, adesea pentru presă; director Remus Ștefureac | Georgescu 5,4% (teren 7–12 noiembrie 2024), puternic subestimat |
| CURS | institut vechi, frecvent în consorții de exit-poll | tur 2 2025: Simion 52% (câștigătorul greșit) |
| IRES | fondat de Vasile Dâncu | fără date finale verificate aici |
| Avangarde | Marius Pieleanu; exit-poll-uri | fără date pre-electorale finale verificate aici |
| Sociopol | sondaje frecvente | tur 2 2025: Simion 53% (câștigătorul greșit) |
| BCS | Biroul de Cercetări Sociale | Georgescu 5,8% (teren 7–10 noiembrie 2024) |
| INSOMAR | sondaje electorale | Georgescu 6,8% (teren 14–20 noiembrie 2024) |
| Verifield | sondaje făcute adesea pentru USR | cel mai mare scor Georgescu (10,6%), totuși departe de 22,94%; tur 2 2025 (6 mai): Simion 54,8% (câștigătorul greșit) |
| AtlasIntel | firmă internațională, culegere online; CEO Andrei Roman | tur 2 2025: câștigătorul corect, marjă subestimată |
| IRSOP | sondaje ocazionale | tur 2 2025: Dan 52%, cel mai apropiat dintre cele verificate |
| IMAS, MKOR, FlashData și altele | apar periodic | de evaluat pe istoricul fiecăruia |

**Cum alegeți un institut pentru o primărie [consens practicieni]:** cereți istoricul la alegeri locale comparabile (nu la prezidențiale), modul de culegere potrivit localității (față în față în comune, mixt în orașe), raportul metodologic complet, datele brute, plus clauze de confidențialitate și de proprietate asupra datelor. Institutul este, de regulă, operator de date pentru respondenți (GDPR); campania primește microdate anonimizate.

### 5.8 Costuri și caietul de sarcini pentru un sondaj local

Nu am găsit surse publice verificate cu prețuri pentru sondaje locale în România, așa că nu dau cifre. Costul depinde de: n (numărul de interviuri), mod (față în față costă cel mai mult), durata chestionarului, dificultatea țintei (tineri, rural), numărul de zile de teren, ponderare și livrabile. Procedura recomandată ✅:

1. cereți oferte de la cel puțin trei institute, pe același caiet de sarcini;
2. caietul conține: populația-țintă (alegători din UAT), n și marja acceptată, modul, durata maximă, cotele și ponderarea, termenul, livrabilele (date brute, tabele, raport, prezentare), confidențialitatea, regimul GDPR și interdicția de a revinde datele;
3. plătiți prin mandatarul financiar dacă sondajul este cheltuială de campanie (Legea 334/2006) și păstrați documentele;
4. dacă rapoartele detaliate de venituri și cheltuieli publicate de AEP pentru alegerile anterioare conțin linii de sondaje, folosiți-le ca reper public de preț.

### 5.9 Reguli legale pentru sondaje în campania locală

Conform Legii 115/2015 (textul inițial din 2015, verificat pe o copie publică; reverificați forma consolidată în 2028):

- **Art. 73 alin. (1):** sondajele de opinie din campanie trebuie însoțite de: denumirea instituției care le-a realizat; data sau intervalul și metodologia; dimensiunea eșantionului și marja maximă de eroare; cine a solicitat și cine a plătit sondajul.
- **Art. 73 alin. (2):** televoturile și sondajele stradale nu pot fi prezentate ca reprezentative pentru opinia publică sau pentru un grup social ori etnic.
- **Art. 74:** „Cu 48 de ore înainte de ziua votării sunt interzise: a) prezentarea de sondaje de opinie sau difuzarea de spoturi de publicitate electorală”, alături de alte interdicții, inclusiv comentariile privind campania electorală.
- **Art. 75:** sondajele la ieșirea de la urne (exit-poll) se fac numai de institute, companii sau ONG-uri acreditate de Biroul Electoral Central; operatorii pot lucra în zona din jurul secției, dar nu în secție; rezultatele nu pot fi publicate înainte de închiderea votării (la localele din 2024, comasate cu europarlamentarele, urnele s-au închis la 22:00).
- **Art. 78:** încălcările art. 66–77 se sancționează potrivit Legii audiovizualului nr. 504/2002, de către CNA, din oficiu sau la sesizare. Atenție: art. 66–77, inclusiv regulile pentru sondaje, fac parte din secțiunea despre campania în audiovizual; aplicarea lor presei scrise și online este discutabilă, dar practica prudentă este ca sondajele să respecte aceleași reguli de transparență pe toate canalele și să nu mai fie publicate în ultimele 48 de ore [interpretare].
- **Campania electorală:** începe cu 30 de zile înainte de ziua votării și se încheie sâmbătă, la ora 7:00, înaintea zilei votării (art. 64).

## 6. Stiva legală de date pentru o campanie de primar în 2028

Aceasta este partea operațională principală. Arhitectura recomandată are trei straturi:

1. **Date publice agregate** (rezultate și prezență pe secție, delimitări, recensământ) → harta voturilor ✅.
2. **Date proprii consimțite** (CRM de susținători, voluntari, abonați) → contact individual ✅.
3. **Date de cercetare** (sondaje, focus grupuri, experimente) → mesaje și estimări ✅.

Extrasul din Registrul electoral (secțiunea 6.5) este un strat opțional, doar pentru partide, cu riscuri ⚠️.

### 6.1 Inventarul datelor publice

| Sursă | Ce conține | Nivel | Utilizare |
| --- | --- | --- | --- |
| AEP / BEC, rezultate oficiale | voturi pe candidat și partid, înscriși, votanți pe tip de listă, voturi nule, din procesele-verbale | secție de votare | harta susținerii, istoric pe 2016–2025 |
| AEP, platforma de prezență (SIMPV) | prezența pe secție, pe ore, pe tip de listă (permanentă, suplimentară, urnă mobilă) și pe grupe de vârstă și sex | secție de votare | profilul votanților, ținte de mobilizare |
| Dispoziția primarului privind delimitarea secțiilor | străzile și numerele arondate fiecărei secții | stradă, număr | legătura dintre secție și teren |
| INS, Recensământul 2021 | populație după vârstă, sex, educație, etnie, religie, locuințe | UAT, localitate componentă | context demografic |
| INS, TEMPO Online | serii anuale, de exemplu populația după domiciliu pe vârste și sexe | UAT | evoluții 2021–2027 |
| data.gov.ro | seturi de date publicate de instituții, unele electorale și locale | variabil | completări |
| OpenStreetMap, geo-spatial.org, geoportalul ANCPI | străzi, clădiri, limite administrative | geometrie | hărți în QGIS |
| Arhiva Code for Romania | copie de rezervă a datelor de pe prezenta.roaep.ro (CSV și JSON) | secție | acces când site-ul oficial nu răspunde |

Precizări:

- Platforma de prezență a AEP a publicat la scrutinele din 2019–2025 date pe fiecare secție, pe ore, pe tip de listă și pe vârstă și sex, cu export CSV [consens practicieni; în timpul acestei cercetări site-ul a cerut verificare anti-robot, deci coloanele exacte trebuie verificate la descărcare].
- Secțiile au între 50 și 2.000 de alegători arondați (Legea 208/2015, art. 21 alin. 5). Numerotarea și limitele se schimbă între alegeri, deci aveți nevoie de un tabel de corespondență între ani, construit după adresa și denumirea secției.
- La alegerile locale se votează în localitatea de domiciliu sau de reședință, deci datele pe secție sunt relevante pentru oraș. Atenție la creșterile bruște de înscriși prin viză de reședință (vezi secțiunea 8).
- Repere naționale: la localele din 9 iunie 2024, prezența a fost circa 50% (BEC: 49,95% la închiderea urnelor), cu 58,98% în rural și 43,04% în urban (Agerpres, pe baza datelor AEP). La alegerea parțială pentru primarul general al Bucureștiului din 7 decembrie 2025, prezența a fost 32,64%.

### 6.2 Cum descărcați, curățați și uniți datele (instrumente gratuite)

**Pasul 1: tabelul-mamă pe secții.** Cheia unică: cod SIRUTA al UAT + numărul secției + anul alegerilor. Fiecare rând este o secție la un anumit scrutin.

**Pasul 2: rezultatele.** Pentru fiecare scrutin relevant (locale 2016, 2020, 2024; prezidențiale 2019, 2025 turul 1 și 2; parlamentare 2024; europarlamentare 2019 și 2024; parțiale 2025, unde e cazul), descărcați fișierul CSV cu procesele-verbale pe secții, filtrați UAT-ul vostru și păstrați: înscriși, votanți, voturi valabile, voturi pe fiecare competitor relevant, voturi nule.

**Pasul 3: prezența și profilul votanților.** Din CSV-ul de prezență păstrați pe secție: votanți pe lista permanentă, pe listele suplimentare, la urna mobilă și distribuția pe grupe de vârstă și sex. Calculați ponderea fiecărei grupe în totalul votanților secției (de exemplu, procentul de votanți 65+). Atenție: numitorul pe grupe de vârstă (câți alegători înscriși din fiecare grupă) nu este, de regulă, publicat pe secție; folosiți compoziția votanților, nu rata de prezență pe vârste.

**Pasul 4: geografia.** Luați dispoziția primarului privind delimitarea secțiilor (publicată pe site-ul primăriei înaintea fiecărui scrutin) și transformați-o într-un tabel: secție, stradă, interval de numere, par sau impar. În QGIS: încărcați străzile din OpenStreetMap, selectați segmentele fiecărei secții și desenați poligoanele aproximative ale secțiilor. Dacă nu aveți delimitarea, poligoanele Voronoi construite în jurul adreselor secțiilor sunt doar o aproximare grosieră.

**Pasul 5: context.** Adăugați indicatori de UAT sau de sat (recensământ, TEMPO) și indicatori proprii pe secție: tipul de locuire (blocuri, case, mixt), instituții (școli, piețe, biserici), proiecte locale vizibile.

**Pasul 6: indicatori calculați pe secție:**

- prezența la fiecare scrutin și diferența dintre prezența la locale și la prezidențiale (cât electorat „doarme” la locale);
- cota fiecărui competitor și variația ei între scrutine (volatilitate);
- ponderea votanților tineri și vârstnici;
- ponderea listelor suplimentare și a urnei mobile (anomaliile se semnalează juridic, nu se exploatează);
- creșterea numărului de înscriși față de scrutinul anterior.

**Instrumente:**

- **Foaie de calcul** (LibreOffice Calc, Excel cu Power Query sau Google Sheets): suficientă pentru comune și orașe. Funcții utile: `XLOOKUP` sau `INDEX`/`MATCH` pentru unirea tabelelor după cheie, `SUMIFS` pentru agregări, tabele pivot pentru comparații între scrutine.
- **QGIS** (gratuit): unirea tabelului-mamă cu poligoanele secțiilor („Join attributes by field value”) și hărți tematice pe prezență, cotă și prioritate.
- **Python cu pandas și geopandas:** pentru municipii, sectoare și București; operațiile de bază sunt `read_csv`, filtrarea după UAT, `merge` pe cheia secției, `groupby` pentru agregări și exportul înapoi în CSV pentru QGIS sau tablou de bord.
- **Tablou de bord:** Looker Studio sau Metabase, conectate la tabelul-mamă.

Toate aceste date sunt publice și agregate, deci nu intră sub GDPR ✅. Imediat ce adăugați nume de persoane, intrați sub GDPR.

### 6.3 Targetarea pe secții: bază, swing, adversar și „numărul de victorie”

**Notații pe secție s:** R = alegători înscriși; t = prezența estimată; T = R × t (votanți estimați); p = cota estimată a candidatului nostru; q = cota principalului rival; u = 1 − p − q (alții și nehotărâți).

**Estimarea lui p și q:** porniți de la rezultatele comparabile (locale 2024 pentru partid sau pentru candidați asemănători), ajustați cu sondajul de referință și cu informațiile din teren. Pentru un candidat nou, folosiți media mai multor scrutine și reduceți încrederea.

**Segmentarea:**

- **Bază:** p − q ≥ +10 puncte → prioritate mobilizare (mai ales unde prezența e scăzută).
- **Swing:** |p − q| < 10 puncte sau volatilitate mare între scrutine → persuasiune plus mobilizare țintită.
- **Adversar:** p − q ≤ −10 puncte → fără mobilizare generală; contact doar cu susținătorii identificați.

**Randamentul net al mobilizării neselective.** Dacă într-o secție creșteți prezența fără să alegeți pe cine aduceți la vot (fluturași „votează!”, evenimente deschise), fiecare votant suplimentar vă aduce net p − q voturi față de rival. Într-o secție cu p = 30% și q = 50%, mobilizarea generală **îl ajută pe rival** (−0,20 voturi nete pentru fiecare votant în plus).

**Numărul de victorie (win number).** Primarul se alege într-un singur tur, cu majoritate relativă: „Este declarat ales primar candidatul care a întrunit cel mai mare număr de voturi valabil exprimate” (Legea 115/2015, art. 101 alin. 2; în caz de balotaj, art. 101 alin. 3 prevede un nou tur, la două săptămâni, doar între candidații aflați la egalitate). Formula de lucru:

- votanți estimați: T = Σ T_s (calculați pentru scenariile de prezență scăzută, medie și ridicată);
- numărul de victorie: W = voturile proiectate ale celui mai puternic rival + o marjă de siguranță (de exemplu, 2–3% din T);
- deficitul de acoperit: D = W − voturile noastre proiectate.

Dacă se reintroduce turul doi (proiecte depuse în 2025–2026, secțiunea 9), în turul doi W₂ = 50% din voturile valabile + 1.

**Exemplu numeric complet (oraș fictiv cu 6 secții și 9.000 de alegători).** Parametrii de persuasiune și mobilizare de mai jos sunt **ipotetici**, aleși pentru ilustrare; trebuie calibrați local.

| Secție | R | t | T | p | q | Voturi noi | Voturi rival | p − q | Segment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | 1.800 | 42% | 756 | 48% | 30% | 363 | 227 | +18 | bază |
| S2 | 1.700 | 38% | 646 | 40% | 38% | 258 | 245 | +2 | swing |
| S3 | 1.500 | 55% | 825 | 30% | 50% | 248 | 413 | −20 | adversar |
| S4 | 1.600 | 35% | 560 | 45% | 33% | 252 | 185 | +12 | bază |
| S5 | 1.200 | 60% | 720 | 36% | 40% | 259 | 288 | −4 | swing |
| S6 | 1.200 | 47% | 564 | 25% | 55% | 141 | 310 | −30 | adversar |
| Total | 9.000 | 45,2% | 4.071 | 37,4% | 41,0% | 1.521 | 1.668 | −3,6 | pierdem |

Proiecția: pierdem la 147 de voturi. Cu o marjă de siguranță de circa 100 de voturi (2,5% din T), numărul de victorie este W ≈ 1.668 + 100 ≈ 1.770 de voturi (43,5% din votanții estimați), deci deficitul este D = W − 1.521 ≈ 250 de voturi: ținta de câștig net față de rival este de circa +250 de voturi (cele 147 care ne lipsesc plus marja).

**Câștigul net la 100 de conversații** (ipoteze: o conversație de mobilizare cu un susținător îl aduce la vot cu probabilitatea 0,10 × (1 − t); 5% dintre nehotărâții abordați devin votanții noștri, dacă votează (× t); 1% dintre votanții rivalului abordați trec la noi, ceea ce valorează dublu (× t)):

N_s = 100 × [p × 0,10 × (1 − t) + u × 0,05 × t + q × 0,01 × 2 × t]

**Costul:** conversații pe oră de voluntar, după tipul de locuire (ipoteze: blocuri 8, case 6, sat sau periferie 4). **Randamentul pe oră:** E_s = N_s / 100 × conversații pe oră. **Plafonul:** cel mult o conversație la doi alegători înscriși într-o trecere (0,5 × R).

| Secție | N_s la 100 de conversații | Conversații/oră | Voturi nete/oră | Plafon (conversații / ore) |
| --- | --- | --- | --- | --- |
| S4 | 3,54 | 8 | 0,283 | 800 / 100 |
| S1 | 3,50 | 8 | 0,280 | 900 / 112,5 |
| S2 | 3,19 | 8 | 0,255 | 850 / 106,3 |
| S5 | 2,64 | 6 | 0,158 | 600 / 100 |
| S3 | 2,45 | 6 | 0,147 | 750 / 125 |
| S6 | 2,31 | 4 | 0,092 | 600 / 150 |

**Alocarea:** sortați secțiile după voturi nete pe oră și umpleți-le până la plafon, de sus în jos. Cu 20 de voluntari × 3 ore pe săptămână × 6 săptămâni = 360 de ore: S4 (100 de ore, circa 28 de voturi nete), S1 (112,5 ore, circa 31), S2 (106,3 ore, circa 27) și restul de 41 de ore în S5 (circa 7). Total: **circa 93 de voturi nete**, mult sub cele 250 necesare.

**Ce spune exemplul (și de ce merită făcut calculul real):**

1. Cu o singură trecere ușă-la-ușă și 20 de voluntari, campania nu închide deficitul; are nevoie de circa trei ori mai multe ore, de o a doua trecere de mobilizare doar la susținătorii identificați în ultima săptămână, de apeluri către susținătorii care au acceptat să fie contactați și de alte pârghii (timpul candidatului, presa locală, evenimente).
2. Mobilizarea generală în S3 și S6 ar fi contraproductivă (randament net negativ).
3. Cel mai ieftin vot net este în secțiile de bază cu prezență scăzută și blocuri dese.
4. Țineți 10–15% din ore în rezervă pentru ultima săptămână și pentru reacția la datele noi.
5. Recalculați săptămânal cu datele din teren (secțiunea 7).

**Formula simplă de prioritate**, pentru cine nu vrea simularea completă: Prioritate_s = [R_s × (1 − t_s) × max(p_s − q_s, 0) + T_s × u_s × 0,5] / cost_s, unde primul termen măsoară potențialul de mobilizare favorabilă, al doilea potențialul de persuasiune, iar cost_s este numărul de ore necesar pentru a acoperi secția. Ponderea 0,5 este o convenție de lucru, nu un rezultat empiric.

### 6.4 CRM-ul de susținători conform GDPR

**Cine este operatorul.** Pentru un candidat de partid, de regulă partidul (sau filiala cu personalitate juridică), eventual operatori asociați cu organizația locală și cu candidatul, cu acord scris (art. 26 GDPR). Pentru un candidat independent, candidatul însuși. ANSPDCP (nota „Prelucrarea datelor în context electoral”, 21 octombrie 2024) enumeră ca operatori partidele, organizațiile minorităților naționale, alianțele politice și electorale și candidații independenți; pentru dosarele de candidatură și listele de susținători, temeiul este obligația legală (art. 6 alin. 1 lit. c GDPR); orice altă prelucrare trebuie să respecte art. 5, 6 sau 9 GDPR, iar dacă se bazează pe consimțământ, condițiile de la art. 4 pct. 11 și art. 7. Furnizorii (CRM, SMS, email, tipografie, poștă) sunt persoane împuternicite, cu contract de prelucrare (art. 28).

**Temeiurile legale, de la cel mai sigur la cel mai riscant:**

1. **Consimțământ** (art. 6 alin. 1 lit. a): abonare la noutăți, SMS, WhatsApp, voluntariat ✅. Consimțământul trebuie să fie liber, specific, informat, neambiguu, dovedibil și la fel de ușor de retras.
2. **Consimțământ explicit** (art. 9 alin. 2 lit. a) pentru orice informație care dezvăluie opinia politică a unei persoane identificabile (de exemplu, „susținător” sau „nehotărât” notat lângă un nume) ✅. Pe formular: o bifă separată, nebifată implicit, cu text clar.
3. **Membri, foști membri și persoane în contact regulat** cu un partid sau o asociație (art. 9 alin. 2 lit. d): permite prelucrarea fără consimțământ explicit, dar datele nu pot fi divulgate în afara organizației fără consimțământ ✅ pentru lista de membri.
4. **Derogarea românească pentru partide (Legea 190/2018) ⚠️.** Art. 2 alin. 1 lit. f definește „îndeplinirea unei sarcini care servește unui interes public” ca incluzând activitățile partidelor politice, ale organizațiilor minorităților naționale și ale ONG-urilor care servesc obiectivelor prevăzute de lege sau funcționării sistemului democratic. Art. 9 alin. 2 prevede: „Prelucrarea datelor cu caracter personal și special este permisă partidelor politice și organizațiilor cetățenilor aparținând minorităților naționale, organizațiilor neguvernamentale, în vederea realizării obiectivelor acestora, fără consimțământul expres al persoanei vizate, dar cu condiția să se prevadă garanțiile corespunzătoare”, adică informarea persoanei vizate, transparența și garantarea dreptului de rectificare și ștergere (art. 9 alin. 1). Art. 6 adaugă garanții: măsuri tehnice și organizatorice, responsabil cu protecția datelor dacă este cazul, termene de stocare. **De ce este riscant:** GDPR permite asemenea derogări doar pentru interes public substanțial, cu garanții „adecvate și specifice” (considerentul 56, art. 9 alin. 2 lit. g); textul românesc este foarte larg și există precedentul spaniol din 2019, când o prevedere asemănătoare (interes public „numai cu garanții adecvate”, fără ca legea să le definească) a fost anulată (secțiunea 6.8). Conform textului consolidat consultat, singura modificare a Legii 190/2018 a fost Legea 233/2019 (la art. 8), deci art. 9 era în vigoare în forma inițială la data cercetării. Nu se aplică deloc candidaților independenți. Folosiți-o cel mult ca temei de rezervă pentru prelucrări limitate și transparente, nu pentru profilarea opiniilor unor persoane care nu au fost informate.

**CEPD (Declarația 2/2019):** datele publice de pe rețelele sociale rămân protejate; opiniile politice deduse sunt tot date speciale; partidele trebuie să poată demonstra conformitatea; cei targetați trebuie să afle de ce primesc mesajul, cine răspunde și cum își exercită drepturile.

**Ce pot nota voluntarii la ușă:**

- ✅ Fără niciun nume: **fișa agregată** pe bloc sau stradă (uși încercate, uși deschise, conversații, susținători, nehotărâți, adversari, teme ridicate). Nu este dată personală dacă agregarea nu permite identificarea (cel puțin circa 5 gospodării pe unitate; nu raportați pe scară dacă pe scară e o singură familie).
- ✅ Cu consimțământ: nume, telefon, email, strada sau blocul, secția, temele de interes, dorința de a fi voluntar, canalul preferat, data și versiunea textului de consimțământ, voluntarul care a colectat.
- ✅ Doar cu consimțământ explicit separat: nivelul de susținere (1–5) și intenția de vot.
- ⛔ Niciodată: CNP, serie și număr de act de identitate, fotografii ale actelor, religie, etnie, sănătate, note despre viața personală, informații despre terți („vecinul de la 4 e cu X”), înregistrări audio sau video fără acord.

**Model de informare scurtă (pe formular, la ușă sau online) ✅:**

> „[Operator: Partidul X, Organizația Y / Candidatul independent Z, adresă, email]. Folosim datele tale ca să te informăm despre campanie și să te invităm la voluntariat și evenimente. Temei: consimțământul tău; pentru informația despre susținere, consimțământul tău explicit. Datele sunt prelucrate de furnizorii noștri tehnici, pe bază de contract; nu le vindem și nu le dăm altcuiva. Le păstrăm până la [data, de exemplu 6 luni după alegeri], apoi le ștergem, dacă nu ne spui că vrei să rămâi în contact. Poți cere oricând acces, rectificare sau ștergere, îți poți retrage consimțământul și poți depune plângere la ANSPDCP. Contact pentru protecția datelor: [email].”

**Documentația obligatorie:**

- **Registrul activităților de prelucrare** (art. 30): operator și responsabil DPO, scopuri, categorii de persoane și de date, destinatari, transferuri în afara UE, termene de ștergere, măsuri de securitate.
- **Evaluarea de impact (DPIA, art. 35):** obligatorie la prelucrarea pe scară largă a datelor speciale și la profilare sistematică; ANSPDCP are o listă națională a operațiunilor care necesită DPIA (Decizia nr. 174 din 18 octombrie 2018; verificați forma actuală). Pentru o comună cu câteva sute de contacte, o DPIA simplificată este bună practică; pentru un partid, un sector sau București, este obligatorie în practică.
- **Responsabil cu protecția datelor (DPO, art. 37):** obligatoriu dacă activitatea principală presupune prelucrarea pe scară largă a datelor speciale (cazul CRM-urilor de partid).
- **Termene de păstrare:** contacte de campanie: ștergere sau anonimizare la circa 6 luni după alegeri, dacă nu există reconfirmare; voluntari: pe durata relației plus un termen scurt; date financiare și donatori: conform obligațiilor legale de raportare (Legea 334/2006).
- **Securitate:** autentificare în doi pași, acces pe roluri (voluntarul vede doar zona lui și câmpurile minime), fără exporturi pe telefoane personale, laptopuri criptate, jurnal de acces, retragerea accesului la plecarea unui voluntar, procedură de incident (notificare la ANSPDCP în 72 de ore, art. 33).
- **Drepturile persoanelor:** răspuns în cel mult o lună; o listă de suprimare (doar datele minime) pentru cei care au cerut să nu mai fie contactați.

**Instrumente (verificați înainte de contract găzduirea, contractul de prelucrare și transferurile în afara UE; nu le-am putut reverifica în această sesiune):**

| Instrument | Tip | Puncte forte | Atenție |
| --- | --- | --- | --- |
| CiviCRM | open source, găzduire proprie pe server în UE | control total asupra datelor, cost redus de licență | necesită administrator tehnic |
| Qomon | firmă franceză, aplicație pentru teren | construită pentru campanii europene și ușă-la-ușă | verificați prețul și găzduirea |
| Ecanvasser | firmă irlandeză, aplicație ușă-la-ușă | hărți de teren, fișe de conversație | verificați găzduirea |
| NationBuilder | firmă americană | site, CRM și email integrate | transfer în SUA: Data Privacy Framework sau clauze contractuale |
| Action Network | organizație americană | email și petiții pentru organizații progresiste | transfer în SUA; interfață în engleză |
| KoboToolbox | open source, folosit de ONG-uri | formulare de teren offline | verificați instanța europeană |
| Foaie de calcul criptată | LibreOffice sau Excel | suficientă în comune | disciplină strictă de acces |

Transferurile către furnizori din SUA se pot baza pe decizia de adecvare UE–SUA (Data Privacy Framework, 10 iulie 2023), dacă furnizorul este certificat, sau pe clauze contractuale standard. Decizia este fragilă: potrivit Wikipedia, în iunie 2026 Curtea Supremă a SUA (Trump v. Slaughter) a eliminat protecția membrilor FTC împotriva revocării, iar noyb a anunțat o acțiune pentru anularea DPF [neverificat dincolo de Wikipedia]; verificați statutul deciziei înainte de contract. Furnizorul european sau găzduirea proprie reduc riscul.

### 6.5 Extrasul din Registrul electoral și listele electorale

**Ce prevede legea.** Legea 208/2015, art. 49 alin. 4 (textul consolidat verificat pe o oglindă publică, cu modificări până la Legea 202/2020): „Până cel mai târziu cu 10 zile înaintea datei alegerilor, dar nu mai târziu de 24 de ore de la solicitare, primarii sunt obligați să pună la dispoziția partidelor politice, alianțelor politice, alianțelor electorale și organizațiilor cetățenilor aparținând minorităților naționale care participă la alegeri, la cererea și pe cheltuiala acestora, un extras din Registrul electoral, cuprinzând alegătorii din respectiva unitate administrativ-teritorială, respectiv numele, prenumele, data nașterii și domiciliul, precum și secția de votare la care au fost arondați, pe suport electronic sau hârtie.” Legea 115/2015 a avut, în forma inițială, o prevedere asemănătoare pentru alegerile locale (art. 17 alin. 2: nume, prenume, data nașterii și domiciliul, fără secția de votare în textul din 2015); verificați forma consolidată din 2028.

Puncte cheie:

- **Nu include CNP-ul** (spre deosebire de unele declarații publice din 2025) și nici istoricul de vot.
- **Nu pot cere candidații independenți**; doar partidele, alianțele și organizațiile minorităților care participă la alegeri.
- Legea dă accesul, dar **nu scutește de GDPR**: scopul trebuie să fie electoral, persoanele trebuie informate (art. 14), datele trebuie minimizate, securizate și șterse după alegeri.

**Cazul AUR, 2025–2026.** În campania prezidențială din 2025, AUR a trimis prin poștă plicuri personalizate cu mesaje ale lui George Simion către pensionari. Simion a declarat (G4Media, 30 aprilie 2025) că datele provin din Registrul electoral, la care partidele au acces prin lege, că a trimis scrisori celor de peste 65 de ani, „în jur de 2 sau 3 milioane”, și că partidul ar avea inclusiv CNP-urile; presa a citat cifre între 1 și 3 milioane de scrisori. AEP a anunțat pe 25 aprilie 2025 că înaintează plângerile cetățenilor către ANSPDCP și a amintit că oamenii își pot exercita drepturile de acces și ștergere direct față de partid; ANSPDCP a deschis o investigație (HotNews, 29 aprilie 2025), precizând că fiecare operator trebuie să-și analizeze temeiul legal. Ce a urmat, din comunicatele ANSPDCP:

- **Iunie 2025 (comunicat din 7 iulie 2025):** AUR a fost amendat cu echivalentul a 10.000 de euro pentru securitate insuficientă (art. 32 și 25 GDPR): o greșeală de configurare a aplicației de membri aur.mobi a permis unor terți să vadă datele susținătorilor, inclusiv CNP, adresă, religie și experiență politică. A primit încă 15.000 de euro pentru că a colectat prin site-urile semnezsivotez.ro și semnezsivotez.org date (inclusiv seria actului de identitate și semnătura) fără temei legal și peste ce era necesar scopului declarat (art. 5 alin. 1 lit. c, art. 6); plângerile fuseseră trimise de AEP, iar partidul a închis site-urile în timpul investigației.
- **Ianuarie 2026 (comunicat din 3 februarie 2026):** AUR a fost amendat cu 5.089 de lei (circa 1.000 de euro) pentru că nu a răspuns cererii de acces, ștergere și opoziție a unei persoane care primise o scrisoare electorală personalizată în 2025 (art. 12 alin. 3–4, raportat la art. 15, 17 și 21 GDPR), cu obligația de a răspunde și de a-și instrui personalul.

Nu am găsit o decizie publică a ANSPDCP care să se pronunțe pe fond asupra folosirii extrasului din Registrul electoral pentru scrisori. Lecțiile practice sunt însă clare: aplicațiile și formularele campaniei trebuie securizate, se colectează doar datele necesare, iar fiecare cerere de acces, ștergere sau opoziție primește răspuns în cel mult o lună.

**Utilizarea legală a extrasului (doar pentru partide) ⚠️:**

1. Cereți extrasul în scris, documentați scopul (comunicare electorală prin poștă pentru scrutinul X) și includeți-l în registrul de prelucrări și în DPIA.
2. Folosiți doar numele și adresa pentru corespondență; data nașterii doar dacă selecția pe vârstă este justificată și transparentă.
3. Includeți în fiecare scrisoare informarea de la art. 14: operatorul, sursa („extras din Registrul electoral, Legea 208/2015, art. 49 alin. 4”), scopul, termenul de ștergere, drepturile, contactul DPO.
4. Nu combinați extrasul cu alte surse (rețele sociale, liste cumpărate, liste de membri) pentru a deduce opinii politice ⛔.
5. Nu îl transmiteți altor persoane sau firme decât împuterniciților cu contract (tipografie, poștă).
6. Ștergeți-l după alegeri și păstrați doar dovada ștergerii și lista de suprimare.

**Varianta de minimizare recomandată:** folosiți extrasul pentru a calcula **agregate pe secție** (numărul de alegători înscriși pe grupe de vârstă, ca numitor pentru prezență), apoi ștergeți datele personale. Obțineți astfel informația de targetare fără să păstrați o bază de date despre persoane ⚠️ (rămâne prelucrare de date, deci cu documentare).

**Listele suplimentare.** La prezidențialele din 2019, Decizia BEC nr. 84/D/2019 a permis reprezentanților competitorilor din secții să obțină copii ale listelor suplimentare „prin orice mijloace, inclusiv prin fotografiere sau filmare”; Asociația Specialiștilor în Confidențialitate și Protecția Datelor a cerut anularea ei, pentru că expunea CNP, adresă, semnătură și date de act de identitate. Dacă obțineți asemenea copii ca observatori, folosiți-le exclusiv pentru verificarea legalității votului și pentru contestații; orice folosire în campanie este ⛔.

### 6.6 Publicitatea digitală după Regulamentul (UE) 2024/900 (TTPA)

**Calendarul:** regulamentul a fost publicat în Jurnalul Oficial la 20 martie 2024, a intrat în vigoare la 9 aprilie 2024 (art. 3 și art. 5 alin. 1 se aplică de atunci) și se aplică în cea mai mare parte de la **10 octombrie 2025** (art. 30). Ghidul Comisiei (Comunicarea C/2025/5514) a fost publicat în Jurnalul Oficial la 10 octombrie 2025. Actele de punere în aplicare pentru repozitoriul european erau prevăzute până la 10 aprilie 2026 (art. 13 alin. 6).

**Definiția (art. 3 pct. 2):** publicitatea politică este pregătirea, plasarea, promovarea, publicarea, livrarea sau difuzarea, prin orice mijloace, a unui mesaj, furnizat în mod normal contra cost sau prin activități interne ori ca parte a unei campanii, (a) de către, pentru sau în numele unui actor politic (dacă nu e de natură pur privată sau comercială) sau (b) care poate și este conceput să influențeze rezultatul unor alegeri, votul sau un proces legislativ ori de reglementare, inclusiv la nivel local.

**Obligațiile principale:**

- **Etichetare și notă de transparență** (art. 11–12) pentru fiecare reclamă politică: mențiunea că este publicitate politică, identitatea sponsorului, alegerile vizate, sumele plătite, informații despre targetare.
- **Repozitoriul european** (art. 13): publisherii online care nu sunt platforme foarte mari încarcă fiecare reclamă și informațiile ei în cel mult 72 de ore de la prima publicare.
- **Targetarea** (art. 18): tehnicile de targetare și de livrare care prelucrează date personale în publicitatea politică online sunt interzise, cu excepția cazului în care sunt îndeplinite cumulativ condițiile: datele au fost colectate de operator de la persoana vizată; persoana și-a dat consimțământul explicit, separat, pentru publicitate politică; nu se face profilare cu date din categoriile speciale (inclusiv deduse). Targetarea persoanelor despre care operatorul știe cu o certitudine rezonabilă că sunt cu cel puțin un an sub vârsta de vot este interzisă (alin. 2). Alin. 3 exceptează comunicările partidelor, fundațiilor, asociațiilor și altor organizații nonprofit către membri, foști membri și abonați (de exemplu, buletinele informative legate de activitatea lor politică), cât timp se bazează exclusiv pe datele de abonare furnizate de aceștia și nu implică targetarea sau selecția suplimentară a destinatarilor și a mesajelor [verificat în textul oficial]. Alin. 4: nu se cere din nou consimțământul cuiva care l-a refuzat prin mijloace automate (în afara unei schimbări substanțiale de circumstanțe), iar cine refuză trebuie să primească o alternativă echivalentă de folosire a serviciului online, fără publicitate politică.
- **Transparența targetării** (art. 19): politică internă publică despre tehnicile folosite, evidențe, explicarea logicii și a parametrilor pentru fiecare reclamă (grupuri țintă, categorii de date, obiective, folosirea inteligenței artificiale, perioada și numărul de persoane atinse), evaluare anuală a riscurilor, link către exercitarea drepturilor.
- **Sponsori din afara UE** (art. 5 alin. 2): în cele trei luni dinaintea alegerilor, serviciile de publicitate politică pot fi furnizate doar cetățenilor UE, resortisanților din țări terțe rezidenți în UE cu drept de vot în statul respectiv și entităților stabilite în UE care nu sunt controlate din afara ei.
- **Păstrarea documentelor:** 7 ani (notele de transparență, art. 12 alin. 4; politica internă de targetare, art. 19).

**Ce au făcut platformele:**

- **Google** a anunțat în noiembrie 2024 că nu mai difuzează publicitate politică în UE înainte de aplicarea TTPA.
- **Meta** a anunțat la 25 iulie 2025 că, de la începutul lui octombrie 2025, nu mai acceptă reclame politice, electorale și pe teme sociale în UE (Facebook, Instagram); postările organice rămân permise. Definiția Meta pentru „teme sociale” este mai largă decât cea din TTPA.
- **TikTok și LinkedIn** nu acceptau deja reclame politice. Pe scurt: marile platforme folosite în România nu mai vând reclame politice.

**Ce rămâne pentru o campanie de primar în 2028:**

- ✅ Conținut organic pe paginile proprii (fără promovare plătită), cu un ritm susținut și cu voluntari care distribuie din conturile lor reale, din convingere.
- ✅ Canale proprii cu abonare: newsletter prin email, canal WhatsApp sau Telegram cu înscriere voluntară, SMS doar cu consimțământ.
- ✅ Reclame pe site-uri de știri locale care acceptă publicitate politică și respectă TTPA (etichetă, notă de transparență, încărcare în repozitoriu). Plasarea contextuală (secțiunea de știri locale a orașului) nu prelucrează date personale.
- ⚠️ Geotargetarea după adresa IP sau după locația dispozitivului înseamnă prelucrare de date personale și intră sub art. 18; evitați-o dacă nu aveți consimțământ explicit.
- ⚠️ Influenceri locali plătiți: ghidul Comisiei arată că pot intra sub obligațiile din capitolul II al TTPA (etichetare, notă de transparență), iar postarea organică fără plată nu este serviciu de publicitate politică; majoritatea platformelor interzic conținutul politic plătit, deci riscul de eliminare și de scandal este mare. Influencerii nedeclarați sunt ⛔ (cazul din 2024, secțiunea 8).
- ✅ Offline: tipărituri, afișaj în locurile stabilite legal, radio și TV locale după regulile CNA, evenimente. Materialele trebuie să respecte și regulile românești de identificare a materialelor de propagandă (Legea 334/2006 și deciziile AEP, de verificat în 2028).

**Alte reguli UE de știut:**

- **DSA (Regulamentul 2022/2065):** platformele foarte mari trebuie să reducă riscurile pentru procesele electorale; Comisia a deschis în decembrie 2024 o procedură formală împotriva TikTok legată de alegerile din România. Pentru campanie contează canalele de raportare a conținutului ilegal.
- **AI Act (Regulamentul 2024/1689):** sistemele de IA concepute pentru a influența alegerile sau votul sunt cu risc ridicat (anexa III), cu excepția instrumentelor logistice de campanie; conținutul deepfake trebuie marcat (art. 50). Verificați calendarul în 2028 (au existat propuneri de amânare).

### 6.7 ePrivacy: SMS, email și apeluri

- **Legea 506/2004, art. 12:** interzice comunicările comerciale prin sisteme automate de apelare, fax, email sau alte metode care folosesc servicii de comunicații electronice, fără consimțământul expres prealabil al destinatarului. Mesajele politice nu sunt strict „comerciale”, dar GDPR cere oricum un temei legal pentru folosirea numărului sau a adresei, iar multe autorități de protecție a datelor tratează mesajele politice ca marketing direct.
- **Regula sigură pentru 2028:** SMS, email, mesaje WhatsApp și apeluri automate doar către persoane care și-au dat consimțământul ✅. Liste de telefoane cumpărate sau extrase din grupuri de Facebook ⛔. Adăugarea oamenilor în grupuri WhatsApp fără acord ⛔ (expune numerele tuturor membrilor). Apeluri făcute de voluntari către numere obținute legal, cu oprirea imediată la cerere ✅.
- **Corespondența poștală nominală:** doar cu date obținute legal (CRM consimțit sau extrasul din Registrul electoral, pentru partide) și cu informarea de la art. 14 ⚠️.
- **Ușă-la-ușă:** nu necesită date personale ✅.

### 6.8 Cazuri de aplicare a legii: ce s-a întâmplat celor care au greșit

| Caz | Ce s-a întâmplat | Lecția |
| --- | --- | --- |
| Spania, Curtea Constituțională, hotărârea 76/2019 (22 mai 2019) | la sesizarea Avocatului Poporului, a anulat doar art. 58 bis alin. 1 din legea electorală (LOREG), introdus în 2018, care declara „de interes public” colectarea de către partide a datelor despre opiniile politice ale oamenilor, „numai cu garanții adecvate”, fără ca legea să stabilească acele garanții; alin. 2 (folosirea datelor de pe site-uri și din surse publice în perioada electorală) nu a fost anulat | o derogare națională largă pentru partide, fără garanții definite în lege, poate fi declarată neconstituțională; relevant pentru art. 9 din Legea 190/2018 |
| Grecia, 2024 | prin Decizia 16/2024 (27 mai 2024), autoritatea de protecție a datelor a amendat-o pe europarlamentara Anna-Michelle Asimakopoulou cu 40.000 de euro pentru emailuri trimise alegătorilor din diaspora înscriși la votul prin corespondență, date ajunse la ea pe filiera partidului, și Ministerul de Interne cu 400.000 de euro pentru măsuri tehnice și organizatorice inadecvate; ea se retrăsese din cursă în martie 2024 și a contestat decizia; partidul Noua Democrație a fost amendat separat în octombrie 2024 | listele electorale sau de vot prin corespondență folosite pentru campanie pot duce la amenzi și la sfârșitul candidaturii |
| România, 2025–2026 (AUR) | ANSPDCP: 10.000 de euro pentru aplicația de membri care expunea CNP, religie și experiență politică; 15.000 de euro pentru colectare fără temei prin site-urile semnezsivotez; circa 1.000 de euro pentru o cerere de acces, ștergere și opoziție fără răspuns, venită de la un destinatar al scrisorilor din 2025 | amenzile sunt mici, dar costul de imagine e mare; autoritatea verifică securitatea, minimizarea și răspunsul la cereri |
| România, 2024 | date personale (inclusiv CNP) ale circa 1.300 de experți electorali au fost expuse dintr-o eroare la AEP | securitatea contează și pentru instituții, și pentru campanii |
| Regatul Unit, 2018–2020 | Facebook amendat cu 500.000 de lire; AggregateIQ, prima notificare de conformare GDPR; audituri ICO ale partidelor | autoritățile urmăresc tot lanțul: partid, firmă de date, platformă |
| SUA, 2019 | FTC: 5 miliarde de dolari pentru Facebook; decizie administrativă că CA a folosit practici înșelătoare | consecințele unei scurgeri de date durează ani |

## 7. Playbook de analiză (totul ✅)

### 7.1 Grila de segmentare

| Segment | Probabilitate mare de vot | Probabilitate mică de vot |
| --- | --- | --- |
| Susținere mare (4–5) | baza sigură: voluntari, ambasadori, donatori mici | mobilizare: prioritatea 1 în ultimele două săptămâni |
| Susținere medie (3) | persuasiune: prioritatea 1 pentru mesaje și pentru timpul candidatului | persuasiune ușoară; mobilizare doar dacă urcă la 4–5 |
| Susținere mică (1–2) | nu investiți, nu antagonizați | nu contactați pentru mobilizare |

La nivel de secție, aceeași grilă se aplică pe p − q și pe prezența estimată (secțiunea 6.3). La nivel individual, se aplică doar persoanelor din CRM care au dat consimțământ explicit pentru nivelul de susținere.

### 7.2 Scorare simplă fără fișier de alegători

- **Scorul secției:** randamentul net pe oră sau formula de prioritate din secțiunea 6.3.
- **Scorul contactului (doar cu consimțământ):** susținere 1–5; intenție de vot 1–3 (sigur, probabil, puțin probabil); participare declarată la localele din 2024 (da, nu, nu știu); implicare (a participat la evenimente, vrea să fie voluntar).
- **Reguli de liste:**
  - listă de mobilizare: susținere ≥ 4 și intenție ≥ 2 (probabil sau puțin probabil);
  - listă de persuasiune: susținere 3, indiferent de intenție, cu prioritate celor care votează sigur;
  - pipeline de voluntari: susținere 5 și implicare;
  - listă de suprimare: cei care au cerut să nu fie contactați.
- **Igiena datelor:** deduplicare după telefon și email, adrese în format standard (stradă, număr, bloc, scară), verificarea existenței consimțământului pentru fiecare câmp sensibil, ștergerea înregistrărilor fără consimțământ valid.

### 7.3 Experimente de teren pe care le poate face o campanie locală

1. **Ușă-la-ușă randomizat pe blocuri sau străzi.** Alegeți 40–60 de blocuri sau străzi din secțiile de bază și swing, grupați-le în perechi asemănătoare (aceeași secție, mărime apropiată) și trageți la sorți în fiecare pereche care primește vizita plus materialul și care doar materialul. Rezultate măsurabile: înscrieri prin coduri QR diferite pe fiecare variantă, un scurt sondaj de verificare făcut de un institut în ambele grupuri (intenție de vot, amintirea contactului). Puterea statistică depinde de numărul de blocuri, nu de numărul de oameni: țintiți cel puțin 20 de unități pe variantă.
2. **Variante de mesaj pe fluturași**, cu adrese scurte sau coduri QR unice: măsurați vizitele și înscrierile pe fiecare variantă.
3. **Teste A/B pe email și SMS** (doar liste consimțite): subiect, oră de trimitere, apel la acțiune. Rata de deschidere este nesigură din cauza protecțiilor de confidențialitate ale clienților de email; măsurați clicurile și înscrierile. Mărimi necesare (putere 80%, prag 5%): pentru a distinge o rată de clic de 2% de una de 3% sunt necesari circa 3.800 de destinatari pe variantă; pentru 10% față de 15%, circa 690. Concluzie: listele mici permit doar teste cu diferențe mari.
4. **Experimente de mesaj în sondaje** (secțiunea 5.1): cea mai ieftină metodă de a alege între două mesaje înainte de a tipări sau filma.
5. **Comparația pe secții după vot:** comparați variația prezenței și a cotei față de 2024 între secțiile lucrate intens și cele comparabile lucrate slab. Dovadă slabă (fără randomizare), utilă ca indiciu pentru 2032.

Reguli: grupul de control primește tratamentul standard (sau pe cel nou după măsurare); fără înșelăciune; datele personale doar cu consimțământ.

### 7.4 Indicatori-cheie (KPI) și tabloul de bord

| Nivel | Indicator | Cum se calculează | Frecvență |
| --- | --- | --- | --- |
| Efort | ore de voluntariat pe secție | din fișele de teren | săptămânal |
| Efort | uși încercate, uși deschise, rata de deschidere | fișe agregate | săptămânal |
| Productivitate | conversații pe oră | conversații / ore | săptămânal |
| Rezultat | susținători identificați cu consimțământ | CRM | săptămânal |
| Rezultat | rata de consimțământ | consimțăminte / conversații | săptămânal |
| Rezultat | voluntari noi, abonați noi, donatori mici | CRM | săptămânal |
| Impact | voturi nete estimate pe secție | modelul din secțiunea 6.3 actualizat | săptămânal |
| Impact | intenție de vot, notorietate, imagine netă | sondaje | lunar sau la etapă |
| Calitate | duplicate, câmpuri de consimțământ lipsă | verificare CRM | săptămânal |

Tabloul de bord arată fiecare indicator față de țintă și pe secții, cu harta din QGIS sau Looker Studio. Regula de aur: **nicio decizie de alocare fără cifra de randament pe oră**.

### 7.5 Ritmul săptămânal al datelor

- **Luni:** închiderea datelor săptămânii (import fișe, deduplicare, verificarea consimțămintelor), actualizarea tabloului de bord.
- **Marți:** ședința de strategie: realocarea orelor pe secții după randament, alegerea testelor săptămânii.
- **Miercuri–duminică:** teren; testul A/B pe canalele proprii la mijlocul săptămânii.
- **Lunar:** sondaj de etapă, dacă bugetul permite; reestimarea lui p și q pe secții.
- **Ultimele două săptămâni:** raport zilnic scurt; trecerea de la persuasiune la mobilizarea susținătorilor identificați.
- **Finalul campaniei:** mobilizarea se încheie sâmbătă la 7:00, odată cu campania (Legea 115/2015, art. 64); în ziua votului nu se face propagandă electorală. Planificați apelurile și vizitele finale până vineri seara.
- **Ziua votului:** observatori și delegați instruiți în secții; monitorizarea prezenței oficiale pe ore doar pentru evaluare și pentru detectarea anomaliilor.
- **După vot:** analiza pe secții (ce a funcționat), ștergerea datelor conform politicii de păstrare, raport pentru următorul ciclu.

### 7.6 Șabloane de foi de calcul (coloane)

**A. „Secții” (tabelul-mamă, date publice):** Cod_SIRUTA · UAT · Nr_secție · Nume_secție · Adresă_secție · Străzi_arondate · Înscriși_2024 · Votanți_2024 · Prezență_2024 · Voturi_noi_2024 · Voturi_rival_2024 · Cotă_noi · Cotă_rival · Prezență_prez2025_t2 · Pondere_votanți_65plus · Pondere_votanți_18_34 · Tip_locuire · p_estimat · q_estimat · Segment · Voturi_nete_pe_oră · Ore_alocate · Ore_realizate · Responsabil_zonă.

**B. „Contacte” (CRM, doar cu consimțământ):** ID · Nume · Telefon · Email · Stradă_bloc · Nr_secție · Consimțământ_contact (dată, oră, versiune text) · Consimțământ_explicit_opinie (da/nu, dată) · Susținere_1_5 · Intenție_1_3 · Teme (coduri) · Voluntar (da/nu) · Canal_preferat · Sursa (ușă, eveniment, formular) · Ultimul_contact · Păstrare_până_la · Opoziție_sau_ștergere.

**C. „Fișă agregată de teren” (fără date personale):** Data · Cod_voluntar · Nr_secție · Stradă_bloc · Uși_încercate · Uși_deschise · Conversații · Susținători · Nehotărâți · Adversari · Refuzuri · Materiale_lăsate · Teme_ridicate (fără nume).

**D. „Sondaje” (registru):** Institut · Comanditar · Plătitor · Perioadă_teren · Mod · n · Marjă · Ponderare · Filtru_alegători_probabili · Rezultate_principale · Link_raport · Observații_metodologice.

**E. „Experimente”:** ID_test · Ipoteză · Unitate_de_randomizare · Nr_unități_tratament · Nr_unități_control · Rezultat_măsurat · Efect_estimat · Interval_de_încredere · Decizie.

## 8. Tehnici întunecate: cum le recunoașteți și cum vă apărați (⛔, doar ca informație)

| Tehnică | Caz real | Semne de detectare | Apărare |
| --- | --- | --- | --- |
| Profiluri cumpărate sau extrase din rețele sociale | Cambridge Analytica (87 de milioane de profiluri) | mesaje care arată informații pe care oamenii nu le-au dat campaniei | cererea de acces (art. 15 GDPR) adresată expeditorului, plângere la ANSPDCP, comunicare publică |
| Postări ascunse de demobilizare | Trump 2016 („voter suppression operations”, „Deterrence”); SCL în Trinidad și Tobago | mesaje către un singur grup, care descurajează votul | expunerea publică, contra-mesaj de mobilizare, sesizarea platformei și a AEP |
| Conturi false, boți, astroturfing | prezidențialele din 2024 (anulate de CCR); documente desecretizate și investigații jurnalistice despre rețele coordonate și influenceri plătiți nedeclarați [anecdotic: raportat] | conturi noi, mesaje identice, hashtaguri sincronizate | documentare cu capturi datate, raportare la platformă (DSA), la ANCOM și la AEP, răspuns rapid cu fapte |
| Influenceri plătiți nedeclarați | același caz din 2024 | conținut politic brusc la conturi de divertisment | sesizare AEP și platformă; TTPA cere etichetare |
| Push poll și sondaje false | Carolina de Sud 2000 | „sondaje” fără institut identificabil sau fără metodologie | verificarea informațiilor de la art. 73 din Legea 115/2015; sesizare CNA și BEC |
| Deepfake și conținut fabricat | multiple cazuri europene recente | material audio sau video neverificabil, apărut în ultimele zile | original verificabil pregătit dinainte, raportare rapidă, marcarea obligatorie a conținutului generat cu IA |
| „Turism electoral” prin vize de reședință fictive | relatat în presă la localele din 2024 | creșteri bruște de înscriși pe secție, comune cu prezență anormal de mare | analiza pe secții, observatori, contestații la birourile electorale, plângere penală |
| Abuzuri cu urna mobilă și listele suplimentare | relatate la mai multe scrutine | pondere anormală a urnei mobile sau a listelor suplimentare într-o secție | observatori la urna mobilă, contestații în termen |
| Cumpărarea voturilor | Codul penal, art. 386 (coruperea alegătorilor) | transport organizat, „ajutoare” înainte de vot, prezență anormală | probe, sesizarea poliției și a parchetului |
| Intimidarea alegătorilor, piratare, doxxing | Codul penal (art. 385 și alte infracțiuni) | presiuni la locul de muncă, scurgeri de date | consiliere juridică, sesizare penală, securitate informatică |

**Tabloul de anomalii pe secții ✅** (defensiv, din date publice): semnalați secțiile cu prezență peste 85–90%, cu pondere a urnei mobile mult peste media localității, cu peste 10% mai mulți înscriși decât la scrutinul anterior sau cu salturi ale listelor suplimentare. Pragurile sunt orientative; o anomalie este un motiv de verificare și de observatori, nu o probă. Testele de tip „legea lui Benford” aplicate rezultatelor electorale nu sunt probe [contestat].

## 9. Ce nu am putut verifica și ce trebuie reverificat în 2028

- **Sistemul de vot pentru primar:** în 2025–2026 au fost depuse în Parlament mai multe proiecte pentru revenirea la două tururi (de exemplu, proiectul AUR din februarie 2026 și un proiect semnat de parlamentari SOS, POT și AUR). Nu am găsit dovezi că vreunul a fost adoptat. Data alegerilor locale din 2028 nu era stabilită.
- **Textele consolidate:** Legea 115/2015 (art. 17, 64, 73–78, 101, inclusiv regula balotajului de la art. 101 alin. 3) a fost verificată în forma din 2015; Legea 208/2015 art. 49 alin. 4, într-o formă consolidată până la Legea 202/2020; pentru Legea 190/2018, textul consolidat consultat arată o singură modificare (Legea 233/2019, la art. 8), deci art. 6 și 9 erau în vigoare. Portalul oficial legislatie.just.ro nu a răspuns în timpul cercetării.
- **Autoritatea națională pentru TTPA în România** și regimul sancțiunilor naționale: neverificate.
- **Coloanele exacte ale fișierelor AEP** de prezență și rezultate: site-ul a blocat accesul automat; verificați la descărcare.
- **Investigația ANSPDCP privind scrisorile AUR:** am găsit amenda din ianuarie 2026 pentru o cerere fără răspuns (secțiunea 6.5), dar nu o decizie publică pe fond despre folosirea extrasului din Registrul electoral.
- **Un posibil proiect legislativ al AEP** (fișierul „PROIECT-LPP-v04.08” pe roaep.ro, probabil din august 2026): site-ul a cerut verificare anti-robot, deci nu am confirmat nici existența, nici conținutul [neverificat]; verificați dacă există un proiect care schimbă regulile pentru partide, finanțare sau date.
- **Prețurile sondajelor locale:** nu am găsit surse publice verificate.
- **Acuratețea sondajelor publicate înaintea alegerii din București (decembrie 2025):** neverificată.
- **Unele cifre din istoria SUA** sunt marcate [anecdotic] sau [neverificat] pentru că provin din presă sau din declarațiile actorilor (simulări, numărul de variante de reclame, sume online, citatele Bosworth și Davidsen, cifrele Vote Leave), iar paginile Time, Washington Post, Wired, Bloomberg și New York Times nu au putut fi deschise în această verificare.
