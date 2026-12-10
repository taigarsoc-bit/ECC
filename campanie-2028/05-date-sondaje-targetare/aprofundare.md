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

În 1965, după înfrângerea lui Barry Goldwater, Richard Viguerie a copiat (cu ajutor angajat) numele și adresele a circa 12.500 de donatori ai lui Goldwater din evidențele publice depuse la Grefa Camerei Reprezentanților și a construit pe ele industria de direct mail conservatoare [anecdotic: relatat de Viguerie în propriile cărți]. Lecția care a rămas valabilă 60 de ani: **lista este activul strategic**. Cine deține lista de susținători și donatori poate comunica fără intermediari, poate testa mesaje și poate strânge bani. Versiunea românească legală 2028 este lista proprie construită cu consimțământ (secțiunea 6.4), nu o listă copiată sau cumpărată.

### 2.2 Bush 2004: Voter Vault, TargetPoint și microtargetarea

După alegerile din 2000, câștigate la limită, Comitetul Național Republican (RNC) a testat în 2001–2002 tactici de mobilizare și a construit „72-Hour Task Force”, un program de contact față în față făcut de voluntari în ultimele 72 de ore înainte de vot. Datele erau ținute în **Voter Vault**, baza națională de alegători a RNC [consens practicieni].

Pentru campania de realegere din 2004, Alexander Gage (TargetPoint Consulting) a adus din marketingul comercial **microtargetarea**: fișierul de alegători a fost combinat cu date de consum (abonamente, tipuri de mașini, venit estimat) și cu sondaje foarte mari; modele statistice au împărțit alegătorii în zeci de segmente cu probabilități de susținere și teme prioritare. Avantajul cel mai citat: identificarea alegătorilor favorabili republicanilor care trăiau în zone democrate, invizibili pentru targetarea geografică clasică. Mecanismul este descris în *Applebee's America* (Sosnik, Dowd și Fournier, 2006) și în *The Victory Lab* (Sasha Issenberg, 2012). Efectul electoral exact nu a fost măsurat experimental [consens practicieni].

Ce este transferabil în România: logica segmentării și disciplina ultimelor 72 de ore. Ce nu este: combinarea datelor de consum cu listele de alegători (⛔ în UE).

### 2.3 Infrastructura democrată: VAN, VoteBuilder, Catalist, NGP VAN

- **VAN (Voter Activation Network)**, la începutul anilor 2000: software de gestionare a listelor și a „turf”-urilor (zonele de teren) pentru voluntari.
- **VoteBuilder** (DNC, 2007, sub conducerea lui Howard Dean): fișierul național al democraților, pus la dispoziția tuturor candidaților, de la președinție la consilii locale.
- **Catalist** (2006, fondat de Harold Ickes și Laura Quinn): companie care întreține un fișier național de alegători pentru organizațiile progresiste, îmbogățit și actualizat continuu.
- **NGP VAN** (2010): fuziunea dintre NGP (software de strângere de fonduri și conformitate) și VAN.

Lecția instituțională [consens practicieni]: avantajul de date se construiește **între alegeri**, nu în cele 30 de zile de campanie. Un partid sau un candidat care vrea să câștige în 2028 trebuie să înceapă colectarea legală de date (voluntari, abonați, semnături de petiții locale, participanți la evenimente) din 2026–2027.

### 2.4 Obama 2008: organizare online și scoruri individuale

Campania Obama 2008 a combinat platforma **MyBarackObama.com** (construită de Blue State Digital, cu Chris Hughes coordonând organizarea online) cu targetarea condusă de Ken Strasma (Strategic Telemetry). Fiecare alegător avea două scoruri: probabilitatea de a vota și probabilitatea de a-l susține pe Obama [verificat: Issenberg, MIT Technology Review, 2012]. Strângerea de fonduri online a fost raportată la circa jumătate de miliard de dolari (Washington Post, noiembrie 2008) [anecdotic: cifră raportată de presă].

### 2.5 Obama 2012: „Peștera”, Narwhal, Dashboard, Optimizer și experimentele

Cea mai citată operațiune de date din istoria campaniilor. Faptele de mai jos sunt verificate în articolul lui Sasha Issenberg din MIT Technology Review (decembrie 2012), cu excepțiile marcate:

- **Echipa:** Dan Wagner, director de analiză din iunie 2011, conducea un departament de 54 de oameni instalat într-o cameră fără ferestre poreclită „the Cave” (Peștera).
- **Modelele:** până la circa 1.000 de variabile pe alegător, scoruri actualizate săptămânal (campania McCain din 2008 rulase modelul cam o singură dată). Pe lângă scorurile de susținere și de participare, campania avea **scoruri de persuasiune**: probabilitatea ca un alegător să se mute spre Obama după o conversație cu un voluntar.
- **Experimentele:** cercetători de la Analyst Institute lucrau în campanie. „Experiment-informed programs” atribuiau aleatoriu alegătorilor secvențe de mesaje (de exemplu, scrisori despre sănătate sau despre Medicare după alegerea lui Paul Ryan) și măsurau cine se mută. În februarie 2012, voluntarii au încercat 500.000 de conversații de persuasiune, urmate de sondarea unor alegători aleși aleatoriu, ca să se vadă efectul.
- **Volumul de cercetare:** în fiecare stat-cheie, 5.000–10.000 de interviuri scurte pe săptămână, plus 1.000 de interviuri lungi. Dialerul DNC putea plasa 1,2 milioane de apeluri pe zi.
- **Narwhal:** proiectul care a legat bazele de date separate (email, donații, voluntariat, teren), astfel încât mesajele să țină cont de istoricul fiecărui susținător; manager de produs: Carol Davidsen.
- **Dashboard:** platforma web care transforma voluntariatul într-un joc cu clasamente; **Airwolf** potrivea listele de cereri de vot prin corespondență cu listele de email, ca organizatorii să urmărească buletinele nereturnate.
- **Optimizer (cumpărarea de TV):** ziua era împărțită în 96 de sferturi de oră, iar intervalele de pe 60 de canale erau ordonate după numărul de alegători persuadabili per dolar. Printr-un contract de 350.000 de dolari, Rentrak a potrivit alegătorii persuadabili cu fișierele de facturare ale operatorilor de cablu, folosind identificatori mascați de gospodărie, pentru datele de vizionare din decodoare.
- **Simulările:** campania rula alegerile de 66.000 de ori în fiecare noapte (Michael Scherer, Time, noiembrie 2012) [anecdotic: raportat de presă]. Rayid Ghani a fost „chief scientist” al campaniei.
- **Email și fonduri:** circa 690 de milioane de dolari strânși online, cei mai mulți prin email, cu teste A/B sistematice pe subiectele mesajelor; subiectul „I will be outspent” a adus circa 2,6 milioane de dolari (Joshua Green, Bloomberg Businessweek, noiembrie 2012) [anecdotic: raportat de presă].
- **Facebook „targeted sharing”:** aplicația campaniei căuta în rețeaua de prieteni a susținătorilor persoane de înregistrat, mobilizat sau convins, iar susținătorii le trimiteau ei înșiși mesajele. Funcționa prin aceeași interfață de „permisiuni ale prietenilor” pe care avea să o exploateze Kogan. În martie 2018, Carol Davidsen a declarat public că Facebook a fost surprins că echipa a putut „suck out the whole social graph” (extrage întregul graf social), dar nu a oprit-o [anecdotic: declarație publică]. Diferența față de Cambridge Analytica era de consimțământ și transparență, nu de tehnologie. Facebook a închis accesul la datele prietenilor odată cu versiunea 2.0 a API-ului (anunțată în 2014, aplicată pe deplin în 2015).

Ce este transferabil legal în România 2028: **experimentele randomizate** (pe străzi și blocuri), **integrarea datelor proprii** (un singur CRM pentru voluntari, donatori, abonați), **testarea A/B** pe emailuri și pagini, **alocarea media după costul per alegător-țintă** (în varianta agregată: ce post local de radio sau ce publicație ajunge la ce cartier). Ce nu este transferabil: scorurile individuale construite pe date neconsimțite și extragerea datelor prietenilor.

### 2.6 Când modelul eșuează: ORCA (Romney 2012) și Ada (Clinton 2016)

- **ORCA:** aplicația campaniei Romney pentru ziua votului trebuia să permită zecilor de mii de voluntari din secții (circa 37.000, conform presei) să raporteze cine a votat, ca să se redirecționeze mobilizarea. A cedat în ziua alegerilor (probleme de autentificare și de capacitate, fără test real înainte) [anecdotic].
- **Ada:** algoritmul echipei de analiză a lui Hillary Clinton (Elan Kriegel) rula, potrivit Washington Post, circa 400.000 de simulări pe zi și ghida alocarea resurselor; campania a investit puțin în Michigan și Wisconsin, state pierdute la limită [anecdotic: raportat de presă].

Lecții [consens practicieni]: (1) nicio tehnologie nou-nouță în ziua votului; (2) un model este la fel de bun ca ipotezele sale despre cine va vota; (3) rapoartele din teren și datele „moi” trebuie să poată contrazice modelul.

### 2.7 Trump 2016: Project Alamo și industrializarea testării

- **Oamenii și banii:** Brad Parscale (firma Giles-Parscale, San Antonio), numit director de media digitală în iunie 2016; firma a încasat circa 94 de milioane de dolari pe parcursul ciclului electoral, mare parte transferați mai departe în publicitate [verificat: Wikipedia, pagina Brad Parscale].
- **Datele:** „Project Alamo” era baza de date care alimenta reclamele sociale, construită peste datele RNC (în care republicanii investiseră masiv după analiza autocritică din 2013).
- **Tehnica:** încărcarea listelor în Facebook (Custom Audiences, potrivire după email/telefon), extinderea cu Lookalike Audiences (oameni asemănători celor din listă) și testarea a zeci de mii de variante de reclame (culori, fețe, sloganuri). Parscale a declarat că rulau 50.000–60.000 de variante pe zi, iar Wired a relatat 175.000 de variante în ziua celei de-a treia dezbateri [anecdotic: declarații și presă].
- **„Embeds”:** angajați Facebook, Google și Twitter au lucrat în echipa campaniei ca să o ajute să folosească la maximum platformele [verificat: Wikipedia]; fenomenul a fost analizat de Daniel Kreiss și Shannon McGregor (2018).
- **Strângerea de fonduri:** Facebook a fost în primul rând o mașină de fonduri mici. Parscale, în 2017: „I understood early that Facebook was how Donald Trump was going to win.”
- **Partea întunecată (⛔, doar ca informație):** Bloomberg Businessweek (Joshua Green și Sasha Issenberg, 27 octombrie 2016) a citat un oficial al campaniei: „We have three major voter suppression operations under way”. Ținte: liberali albi idealiști, femei tinere și afro-americani, cu „dark posts” (postări vizibile doar publicului țintit), de exemplu o animație cu remarca din 1996 a lui Hillary Clinton despre „super predators”, trimisă alegătorilor de culoare. În 2020, Channel 4 News a relatat că baza de date a campaniei din 2016 încadrase 3,5 milioane de afro-americani în categoria „Deterrence” (descurajare) [anecdotic: investigații jurnalistice].
- **Evaluarea Facebook:** Andrew Bosworth, director la Facebook, a scris într-un memoriu intern publicat de New York Times în ianuarie 2020 că Trump a rulat „the single best digital ad campaign I've ever seen from any advertiser” [anecdotic].
- **Cambridge Analytica în campania Trump:** potrivit New York Times (martie 2017), directorii CA au recunoscut că firma „never used psychographics in the Trump campaign”, iar consilierii lui Trump i-au descris rolul drept „modest” [verificat: Wikipedia, pagina Cambridge Analytica].

Ce rămâne transferabil în 2028: **testarea sistematică a creativelor** (pe canalele proprii și în sondaje) și **viteza de iterație**. Ce nu mai există în UE: Meta și Google nu mai vând deloc reclame politice în UE din octombrie 2025 (secțiunea 6.6), iar targetarea pe liste încărcate cere consimțământ explicit separat pentru publicitate politică.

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

<!-- CONTINUARE -->
