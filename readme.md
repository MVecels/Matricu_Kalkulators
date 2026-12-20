**Matricu Kalkulators**
**Projekta apraksts un mērķis**
Projekta mērķis ir izveidot interaktīvu matricu kalkulatoru, kas palīdz veikt biežākās darbības ar matricām un risināt lineāru vienādojumu sistēmas. Lietotājs izvēlas aprēķina veidu, norāda matricu izmērus un ievada elementus. Programma aprēķina rezultātu un vairākos gadījumos parāda arī aprēķina gaitu.
Programma ir izveidota Jupyter Notebook vidē, izmantojot Python un ipywidgets interaktīvo ievades elementu veidošanai.
**Galvenās iespējas**
**Matricu darbības**
Divu matricu saskaitīšana, ja to izmēri sakrīt.
Divu matricu reizināšana, ja pirmās matricas kolonnu skaits sakrīt ar otrās matricas rindu skaitu.
Determinanta aprēķināšana kvadrātmatricām.
Matricas elementu summas aprēķināšana.
Matricas transponēšana.
Matricas rangs un inversā matrica
Matricas ranga noteikšana, izmantojot Gausa–Žordāna pārveidojumus.
Inversās matricas aprēķināšana kvadrātmatricai.
Pārbaude, vai matrica ir singulāra un vai inversā matrica eksistē.
Inversās matricas pārbaude, reizinot sākotnējo matricu ar iegūto inverso matricu.
Lineāru vienādojumu sistēmas
Sistēmu risināšanai pieejamas trīs metodes:
Gausa metode;
Gausa–Žordāna metode;
Krāmera metode.
Programma izvērtē, vai sistēmai nav atrisinājumu, ir viens atrisinājums vai ir bezgalīgi daudz atrisinājumu. Aprēķinu gaitas attēlošanu var ieslēgt vai izslēgt.
Ievadē iespējams izmantot veselus skaitļus, decimāldaļas ar punktu vai komatu, kā arī daļskaitļus, piemēram, 1/3.
**Projekta autori**
Armands Bečers, Mareks Vecels un Dāvis Vecziediņš
**Dalībnieku ieguldījums**
Armands Bečers:
Matricu ievades saskarnes un pamata matricu darbību izstrāde: saskaitīšana, reizināšana, transponēšana un determinanta aprēķins.
Mareks Vecels:
Matricas ranga un inversās matricas aprēķina izstrāde, singulāras matricas pārbaude un rezultātu pārbaudes.
Dāvis Vecziediņš:
Lineāru vienādojumu sistēmu risināšanas metožu izstrāde un projekta dokumentācijas/README noformēšana.
**Nepieciešamā programmatūra un bibliotēkas**
*Python 3*
*Jupyter Notebook* — Notebook palaišanai.
*ipywidgets* interaktīvo ievades lauku, izvēļņu un pogu izveidei.
Python standarta bibliotēkas:
*fractions* precīzai darbībai ar daļskaitļiem;
*contextlib* un io aprēķinu izvades uztveršanai un parādīšanai.
*IPython.display* tiek izmantots Jupyter vidē, lai parādītu interaktīvos elementus. Atsevišķi NumPy, SciPy vai Matplotlib šī Notebook kodā netiek importēti.
**Instalēšana un palaišana**
Atver vidi jupyterlab
Atver tajā failu *BM0175_Matricu_kalkulators.ipynb*
Izvēlies Run → Run All Cells.
Ritiniet līdz pēdējai šūnai. Izvēlnē Aprēķina veids izvēlies nepieciešamo darbību, norādi matricas vai sistēmas izmērus un spied Izveidot laukus.
Ievadi skaitļus un spied Aprēķināt vai Atrisināt.
**Secinājumi**
Izstrādātais matricu kalkulators apvieno vairākas būtiskas lineārās algebras darbības vienā interaktīvā Python programmā. Tas ļauj veikt matricu saskaitīšanu un reizināšanu, aprēķināt determinantu un elementu summu, transponēt matricu, noteikt tās rangu un aprēķināt inverso matricu.
Lineāru vienādojumu sistēmu risināšanai programmā ir pieejamas trīs metodes — Gausa, Gausa–Žordāna un Krāmera metode. Dažādu metožu iekļaušana ļauj salīdzināt risināšanas pieejas un noteikt, vai sistēmai ir viens atrisinājums, bezgalīgi daudz atrisinājumu vai nav atrisinājuma.
Interaktīvā saskarne, kas veidota ar ipywidgets, padara programmu ērtāk lietojamu: lietotājs var izvēlēties aprēķina veidu, norādīt matricas vai sistēmas izmērus un ievadīt nepieciešamos skaitļus, neveicot izmaiņas pašā programmas kodā.
Fraction izmantošana ļauj veikt aprēķinus ar daļskaitļiem un daudzos gadījumos saglabāt precīzas vērtības, nevis uzreiz pārvērst tās decimāldaļās. Tas ir īpaši noderīgi, risinot lineāru vienādojumu sistēmas.
Automātiskās pārbaudes apliecina, ka iekļautie sistēmu risināšanas piemēri izpildās sagaidāmi.