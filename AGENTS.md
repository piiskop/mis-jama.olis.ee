# Jamapäeviku avaldamine

- Kirjuta eesti keeles ja säilita hele kujundus. Allkiri: `peacecop kalmer:`.
- Host on `https://mis-jama.olis.ee/`, pealkiri „Mis jama oli see?”. Igal lõpetatud päeval on oma kuupäevaga aadress.
- Uue päeva sisu põhineb ainult selle päeva kinnitatud vestlustel. Leia allikad Personal Contexti kaudu, vajadusel loe vastavad Library failid. Ära avalda paroole, võtmeid, isiklikke kontaktandmeid, õpilaste tuvastatavat infot ega privaatseid piletinumbreid.
- Ära mõtle juhtumeid, lahendusi ega tulemusi välja. Kui päeva kohta ei saa piisavat kontrollitud infot, ära avalda sisutut või oletuslikku päeva; teata takistusest.
- Vanad `public/YYYY-MM-DD/` kataloogid on lõpetatud hetktõmmised: ära neid muuda ega kustuta. Hilisemad arengud lähevad uue päeva kokkuvõttesse.
- Lisa uus päev koos kõigi oma failidega ning säilita vanad lingid `public/index.html` failis.
- Uuenda `public/manifest.json` pikkused ja SHA-256 väärtused. Skeem on `build-manifest.py` failis. Avalda uue päeva failid, arhiivi avaleht ja manifest ühe commit'ina `main` harusse. Kasuta harupea kontrolli, et mitte teiste muudatusi kaotada.
- GitHubi ühenduse blob/tree/commit/ref tööriistad võimaldavad atomaarset avaldamist. Loe tulemus samast commit'ist tagasi. Seejärel kontrolli avalikku ONS-i aadressi; serveri viieminutiline taimer peab olema eraldi paigaldatud. Ära nimeta GitHubi kirjutamist ONS-is avaldamiseks enne kontrolli.
- Serveri viieminutiline allalaadimine on paigaldatud ja 23. oktoobri pärislehega avalikult kontrollitud. Igapäevase koostamise ülesanne „Eilse päeva jamapäevik” on aktiivne: iga päev 08.00 Europe/Tallinn. Loe `AUTOMATION.md`. Ajastuse aktiveerimine ei tõenda jooksu tulemust; kontrolli iga kord GitHubi commit'i ja avalikku kuupäevaaadressi eraldi.

- Pildid: säilita avalehe `#pildid` pildilisa ja selle suurendatav vaade. Lisa uute päevade lugude juurde olemasolevad kontrollitud kuvatõmmised, kui need aitavad juhtumit mõista. Avalda ainult avaldamiseks sobiv pildifail: peida tundlik info failist endast, mitte CSS-iga. Ära lavasta ega genereeri veatõendi pähe kuvatõmmiseid. Märgi pildistamise aeg, kui see erineb loo päevast. Uue päeva pildid paiguta sama päeva kataloogi ja lisa manifesti; server lubab kuni 20 faili, kuni 2 MB faili ja kuni 10 MB päeva kohta. Kui sobivat pilti ei ole, avalda lugu ilma pildita.

- Sisupilt peab näitama konkreetset juhtumit (tõrge, veateade, probleemne vaade või selle lahendust selgitav võrdlus). Ära lisa päeviku enda kuvatõmmist sisupildi asemele. Avalehe kolm algset kuvatõmmist seostuvad Whitebophiri looga; säilita nende allkirjad ja seosed.

- Kasutaja tellis 24.10.2026 olemasoleva Whitebophiri loo sisupiltide paigutuse paranduse: kolm algset pilti peavad olema ka loo dialoogis, mitte ainult arhiivi avalehel. See üks visuaalne erand puudutab 23.10.2026 app.js-i ja style.css-i; loo faktid ja seisud säilivad. Serveris rakendatakse see käsitsi `server/install-story-images.py` abil, mis kontrollib vanu räsisid ja teeb varukoopia. Tulevaste päevade pildid paiguta kohe loo sisse.

- 24.10 kasutaja nõudis kõigi lugude ülevaatamist. IMAGE-AUDIT.md näitab 12 loo tegelikku seisu. Kuuel lool on pildid, ülejäänutel puudub praegu avaldamiskõlblik pilt. Kasutaja tellitud visuaalne parandus hõlmab mõlema päeva app.js ja style.css faile; tekste ei muudetud. Ühine install-story-images.py käsitleb mõlemat päeva ja varasemat Whitebophiri versiooni. Tulevaste päevade pildiseosed tuleb luua selle päeva allikatest; ära kopeeri vana päeva imageIds seoseid uude päeva.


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


28.10.2026 kasutaja tellis olemasolevate lugude sisulise täiendamise korratavate lahendussammudega. See erand hõlmab 22.–27.10 kuut päevafaili; muudatused ja kontrollitud teabelüngad on STORY-DETAILS-AUDIT.md failis. Serveris rakendab need server/install-story-details.py (räsikontroll, varukoopia, ühine uuenduslukk ja vea korral taastamine). Päevade lõpuseisud ja pildid säilivad. Ära taasta vanu räsisid ega käsitle seda teadliku täpsustuse asemel uue päeva sündmusena.

## Päeviku kuupäevasõnastus

Kasutaja täpsustus 02.01.2027: kõik arhiivi päevakirjed nimetatakse aasta, kuu omastava käände ja kuu järjestikuse päeva sõnalise järgarvuga: „2027. jaanuari esimese päeva jamapäevik“, „2026. detsembri kolmekümne esimese päeva jamapäevik“. Arhiivi kaardil on see pealkiri, teemade kokkuvõte ja lugude arv jäävad alltekstiks. Kaardi kuupäevamärgis kasutab vormi „2027. JAANUAR“ ja päeva numbrit. Uue päeva lehe kuupäevarida kasutab samasugust sõnalist vormi ning teadetes kasuta sama kuupäevasõnastust; numbriline ISO aadress, datetime ja manifesti kuupäev ei muutu. Juba avaldatud päevakataloogid jäävad muutmata, et mitte rikkuda serveri hetktõmmiste räsikontrolli.

## Teemavaade ja ajajoon (lisatud 02.01.2027)

Arhiivi avalehel on vahetatavad „Päevade järgi” ja „Teemade järgi” vaated. Teema on konkreetse toote, probleemi või asjaajamise ajalugu, mitte üksnes valdkond. Sündmused on vaikimisi kronoloogilises järjestuses; sama teema võib läbida mitu kuupäeva. Päeviku vanad failid ja sisu jäävad muutmata. Arhiivi algses registris on 70 päeva, 331 päevakirje lugu, kaheksa täiendust ehk 339 unikaalset kirjet, sealhulgas 79 teemat. Üks lugu võib kuuluda mitme teema juurde; ära väida, et ühe juhtumi parandamine lahendab teise.

**Andmemudel.** Avalehel on `<script id="topic-data" type="application/json">...` (esialgu kogu JSON inline). See sisaldab `{"version":1,"groups":[["Valdkond",[["stabiilne-teema-id","Teema nimetus",[1,2,...]]]]],"stories":[["YYYY-MM-DD",1,"Loo pealkiri","Täpne lühike seis või algse loo väljavõte","#lugu-1"],...]}`. Teema indeksid on ühekülgsed **1-põhised**, s.t 1 viitab stories[0]. Jätka olemasolevat lugude massiivi, ära sorteeri ega muuda olemasolevaid indekseid, sest teemaviited peavad paika jääma. Päeva järjekorranumber on algse loo asukoht; 99 on arhiivi kuupäevastatud täiendus. Originaalankur on `#lugu-N` või tegelik varasem ID, täienduse puhul `#taiendus-YYYY-MM-DD-...`; kui vanemal HTML-artiklil ID puudub, jäta viimane väli tühjaks (UI koostab täpse pealkirjaga tekstifragmendi ning päev jääb igal juhul avatavaks). Väldi algallikas puuduvat järeldust; lisa kasutaja või teenusepakkuja tegelikult kinnitatud seis, eristades soovitust ja püsiparandust.

**Iga uue päeva avaldamisel** uuenda ka teemade andmeid. Loe eelneva harupea arhiivi script#topic-data. Kui sellel on `data-src="YYYY-MM-DD/topics.json"`, loe vastav fail `public/YYYY-MM-DD/topics.json` samast lähtecommit'ist; muidu parsi skripti inline JSON. Seo iga uus lugu ja täiendav arhiivikirje vähemalt ühe sobiva olemasoleva teema või uue konkreetse (stabiilse ID-ga) teemaga. Loo uue päeva kataloogi kogu uuendatud registri JSON `topics.json` ja üksnes selle uue päeva faili manifestikirje koos baitide ja SHA-256-ga. Arhiivis asenda andmeskript vormiga `<script id="topic-data" type="application/json" data-src="YYYY-MM-DD/topics.json"></script>`. Ülejäänud teemavaate kood jääb alles. Nii ei paisu arhiivi avaleht üle serveri 2 MB piiri; uue päeva failide luba on 20 koos HTML/JSON-iga, kuni 18 pildifaili (10 MB kokku). Ära muuda varasemaid päevakatalooge ega varasemaid teemade JSON-hetktõmmiseid. Kui põhijooks on juba päeva avaldanud, aga selle lood puuduvad teemaregistrist, taasta uus täisregister avalehe inline JSON-is ainult avalehe ja manifesti muutmisega; vana päevafaili ei kirjutata üle. Järgmise uue päeva juures taasta data-src osutus värskele JSON-hetktõmmisele. Kui inline mahu piir hakkab ette tulema, ära avalda osalist registrit ega riku serveri piirangut, vaid kasuta uue päevaga kaasas väliseid andmeid.

**Järelkontroll:** Teemavaade peab sisaldama iga avaldatud päeva kõiki lugusid ja kuupäevastatud täiendusi (ka juhul, kui põhiautomaatika päeva juba avaldas). Kontrolli andmeviidete kehtivust ja kõikide lugude kuulumist vähemalt ühte teemasse. Kontrolli avalikult nii päevavaadet kui teemavaadet: vähemalt üks varasem läbiv teema, uue loo teema, otsing, kuupäevaline järjestus ja algse loo avamine. Kontrolli, et vanad päevade lingid, täienduste ankrud ja pildigalerii töötavad. Teemavaate parandamiseks piisab vajadusel arhiivi ja selle manifesti räsikirje uuendusest. Esialgne teemavaade on arhiivi enda osa, mitte eraldi teenus.
