# Igapäevase jooksu tööjuhis

Avalik siht: https://mis-jama.olis.ee/. Sisuhoidla: `piiskop/mis-jama.olis.ee`, haru `main`. Algne privaatne Sitesi projekt on ainult projekti ja ajastuse seos; avaldamiseks uuenda seda GitHubi hoidlat, mitte Sitesi hetktõmmist.

1. Arvuta eelmine kalendripäev ajavööndis `Europe/Tallinn`. Loe `AGENTS.md` ja `public/manifest.json`. Kui päeva kirje on olemas, kontrolli selle avalikku aadressi ning ära tee uut ega muuda olemasolevat kirjet.
2. Otsi Personal Contextist kõiki selle kohaliku päeva jamasid ja probleeme, sealhulgas tehnilisi, tervise-, raha-, töö- ja igapäevaeluga seotud juhtumeid ning nende päeva lõpuks kinnitatud arenguid. Hoia päring laia päevakokkuvõttena; ära eelda eelmise päeva teemasid. Vajadusel loe konkreetne allikas. Erista kasutaja kinnitust assistendi oletusest. Ära lisa järgmisel päeval toimunut eelmise päeva loosse.
3. Kajasta kõiki allikatest kinnitatud jamasid teemast sõltumata, mitte ainult tehnilisi tõrkeid. Tervise- ja rahaasjade juhtumeid ei tohi valdkonna tõttu välja jätta. Avalikul lehel kaitse siiski autentimisandmeid, konto- ja piletinumbreid, isiklikke kontaktandmeid ning õpilaste ja teiste eraisikute tuvastatavat infot; vajaduse korral varja need ka piltidel. Ebapiisavate allikate korral ära loo oletuslikku päeva; teata takistusest.
4. Säilita hele kujundus, eestikeelne tekst ja allkiri. Iga päev saab oma täielikud failid kataloogis `public/YYYY-MM-DD/`. Vaata viimase päeva HTML-i/JS-i kui kujundusnäidet; kohanda kõik kuupäevad, lood, arvud, nupud ja viited päriselt uuele päevale. Ära kopeeri vana päeva sisu uue pähe. Juhtumite arv võib erineda. Kontrolli loendureid, otsingut ning lugude avamist.
5. Lisa arhiivi avalehele uus link, säilitades kõik vanad. Uuenda manifesti ainult uue päeva kirje ning avalehe uue pikkuse ja SHA-256 väärtustega. UTF-8 baidipikkus ja SHA-256 arvutatakse faili täpsest sisust, mitte vormindatud vestlustekstist. Vanu päevakirjeid ega nende faile ei muudeta.
6. GitHubi kaudu saab harupea lugeda `fetch` abil aadressilt `https://api.github.com/repos/piiskop/mis-jama.olis.ee/git/ref/heads/main`. Vastuse `object.sha` on kontrollitud lähtecommit. Selle Git-commiti saab lugeda sama ühendusega aadressilt `https://api.github.com/repos/piiskop/mis-jama.olis.ee/git/commits/<lähtecommit>`; `tree.sha` sobib aluspuuks. Loo uus puu `create_tree` abil (olemasolev aluspuu + ainult uued failid, avaleht ja manifest), commit sama vanemaga ning uuenda `main` viide `expected_sha=<lähtecommit>` ja `force=false` abil. Ära kirjuta harupea konflikti pimesi üle: loe uus pea ja koosta muudatus selle peale uuesti.
7. Loe uued failid `fetch_file` abil täpsest uuest commit'ist tagasi ja võrdle sisuga. Kontrolli, et eelnevad päevad on manifestis säilinud. GitHubi lugemis- ja kirjutamistee katsetati edukalt 24.10.2026.
8. ONS-i `mis-jama-update.timer` kontrollib hoidlat iga viie minuti järel ning laadib alla tervikliku uue päeva. Kontrolli seejärel arhiivi ja uut kuupäevaaadressi lubatud HTTP-lugemise või avaliku veebilehe brauserikontrolliga. Vajadusel oota järgmist kontrolli, hoides kasutaja kursis; ära väida avalikku uuendust üksnes GitHubi commit'i põhjal. Kui avalik kontroll pole võimalik, ütle, et GitHubi avaldamine õnnestus, kuid ONS-i jõudmine jäi kontrollimata.

Tõrke korral säilita eelmised päevad ja avaleht. Ära tee katsetamiseks väljamõeldud avalikku päeva. Sisu koostab ajastatud ChatGPT ülesanne; serveri taimer ainult laadib valmis faile alla ega koosta kokkuvõtteid.

Piltide lisamine: kasutaja soovib lugude juurde päris kuvatõmmiseid ja suuremat pildivaadet. Säilita arhiivi avalehe olemasolev pildilisa uute päevade linkide lisamisel. Kasuta turvalisi, üle vaadatud pildifaile, selget alternatiivteksti ja allkirja; ära avalda tundlikke algpilte. Uue päeva fotod peavad olema selle päeva manifestis. Vanade päevade täiendused saab lisada kuupäevastatud pildilisana avalehele, säilitades hetktõmmised. Avalehe pildid on praegu HTML-i sisse pakitud, sest olemasolev server laadib juurkaustas alla ainult index.html-i; pea kinni 2 MB piirist. Suurema galerii jaoks tuleb serveri allalaadijat eraldi uuendada.


Piltide kontroll enne avaldamist: vaata iga uue loo algsed kuvatõmmised läbi. Enne valmisoleku kinnitamist ava iga lugu ja kontrolli pildi nähtavust ning suurendust. Kui lugu jääb pildita, nimeta konkreetne põhjus lõppvastuses. Ära eemalda pildiviiteid uue päeva loomisel ilma asenduseta. 24.10.2026 kolme loo pildid on kasutaja tellitud visuaalne parandus; app.js sisaldab kärbitud pilte ja ei laadi neid arhiivi avalehelt. Serveri vanade päevade kaitse tõttu paigaldatakse see parandus install-story-images.py abil.


## Lahenduskäigu kohustuslik täpsus

Kasutaja nõue (28.10.2026): päevik peab aitama lugejal sama tõrget diagnoosida ja lahendust korrata. Üldine „sai korda”, „parandatud fail toimib” või „aitas taaskäivitus” ei ole piisav lahenduskirjeldus.

- Kirjelda konkreetne tegevus ja oodatud ning tegelik tulemus: rakendus, asjakohane versioon/operatsioonisüsteem ja vea käivitav samm, kui need on allikas olemas.
- Lahendatud juhtumi juures esita nummerdatud tegelikult tehtud sammud. Anna allikast kontrollitud menüütee, nupu nimi, seadistus ja väärtus, täielik käsk või vajalik kood. Failiparanduse korral selgita, mida failis muudeti; pelk „uus fail” ei ole juhend.
- Kirjelda, kuidas tulemust kontrolliti ja mida kasutaja kinnitas. Erista püsiv parandus, ajutine töövõte ja üksik õnnestunud katse. Ära omista üldisele „toimib” kinnitusele konkreetset eelnenud soovitust ilma tõendita.
- Kui allikas ei sisalda täpset lahenduskäiku, otsi seotud algvestlusest. Kui samme siiski ei selgu, kirjuta „Toimimine kinnitatud; täpsed lahendussammud pole allikast kinnitatud” ja nimeta, milline teave puudub. Ära leiuta nupukombinatsiooni, kestust, käsku ega põhjuslikku seost.
- Lahendamata juhtumil loetle konkreetsed proovitud sammud ja igaühe tulemus ning seni teadmata asjaolu. Assistendi ettepanek on „soovitatud, katsetamata”, kuni kasutaja katse on kinnitatud.
- Pilt täiendab samme, kuid ei asenda neid. Ära täida lugu üldiste ettevaatuslausete või assistendi töö aruandega.
- Enne avaldamist loe iga lahendatud lugu lugejana: kas ta saab tekstis toodud eeldustel toimingu korrata ja tulemust kontrollida? Kui ei, täpsusta või nimeta tõendatud teabelünk.

## Päeviku kuupäevasõnastus

Kasutaja täpsustus 02.01.2027: kõik arhiivi päevakirjed nimetatakse aasta, kuu omastava käände ja kuu järjestikuse päeva sõnalise järgarvuga: „2027. jaanuari esimese päeva jamapäevik“, „2026. detsembri kolmekümne esimese päeva jamapäevik“. Arhiivi kaardil on see pealkiri, teemade kokkuvõte ja lugude arv jäävad alltekstiks. Kaardi kuupäevamärgis kasutab vormi „2027. JAANUAR“ ja päeva numbrit. Uue päeva lehe kuupäevarida kasutab samasugust sõnalist vormi ning teadetes kasuta sama kuupäevasõnastust; numbriline ISO aadress, datetime ja manifesti kuupäev ei muutu. Juba avaldatud päevakataloogid jäävad muutmata, et mitte rikkuda serveri hetktõmmiste räsikontrolli.
