
# Loppudemo

## Ideoita/ajatuksia demon toteukseen liittyen

- Halutaanko että videon tunnelma on enemmän mainos, meemi, esitelmä vai vlogi?
- Varataan video studio DK118 editointia/äänitystä varten? (Oodi myös vaihtoehto)
- Call to action lopussa, missä voidaan mahdollisesti kertoa milloin sovellusta voi kokeilla
- Oletetaanko että katsojat ovat nähneet välidemon? Jos oletetaan näin, niin voidaan olla korostamatta jo näytettyjä toimintoja.
- Korostetaan sopivassa määrin käyttäjän saavaa hyötyä sovelluksesta, eli ongelmia minkä sovellus ratkaisee

### Avauskohtaus (~30s)
<img src="https://github.com/ohtuprojektiryhma/kitsain-backend/blob/main/pictures/kitsain_opening_image.webp" alt="opening scene image, with text saying kitsas, kitsaampi, kitsain" width="400"/>

- Esitellään asiakas ja sovellus tiivistetysti korkealla tasolla
- Visuaalinen osa:
  - Kuva taustalla tai slideshow niin kuin välidemossa, ehkä jokin yksinkertainen animaatio

_Käsikirjoitus:_

**Tervetuloa tutustumaan Kitsain-sovellukseen, älykkääseen keittiökumppaniisi, joka auttaa sinua vähentämään ruokahävikkiä, hallinnoimaan ruokakomeroasi ja suosittelemalla inspiroivia reseptejä sen sisällön perusteella.**

**Ruokahävikki on globaali ongelma, joka vaikuttaa niin ympäristöömme kuin talouteemmekin. Kitsain on suunniteltu torjumaan tätä ongelmaa tarjoamalla helppokäyttöisiä työkaluja ruokavarastosi tehokkaaseen hallintaan ja hyödyntämiseen.**

### Teknologioiden esittely (~1-2 min)

<img src="https://github.com/ohtuprojektiryhma/kitsain-backend/blob/main/pictures/teknologia_kartta.webp" alt="tech chart" width="400"/>

- Tuodaan loppudemon ohjeiden mukaan esille käytetyt teknologiat, samalla tulee esille mitä ollaan tehty myös
- Jos oletetaan että katsojat ovat nähneet välidemon, niin voidaan käydä läpi nopeamminkin
- Voisi luoda suuntaa antavan diagrammin, josta näkee käytetyt teknologiat ja missä sovelluksen osassa ne ovat käytössä

- Visuaalinen osa:
  - Kartta teknologioista taustalla ja mahdollisesti aputekstiä diojen muodossa, tai lyhyitä teknologioihin liittyviä clippejä

_Käsikirjoitus:_

**Katsotaan seuraavaksi minkä teknologioden avulla Kitsain sovellus on rakennettu.**

**Tuni:n 2023 Ohtuprojektin myötä luotiin Kitsain-sovelluksen MVP-version käyttäen Flutteria, ja olemme jatkaneet sen kehittämistä yhteistyössä Tuni:n vuoden 2024 Ohtuprojektin tiimin kanssa. Tähän alkuperäiseen sovellukseen lisäsimme reseptin generointi toiminnon, ja Tuni:n 2024 tiimi some feedin. Sovelluksemme, joka on rakennettu Flutterilla, kommunikoi Pythonilla ja Flask-kirjastolla toteutetun backend-palvelimemme kanssa sekä yhdistyy Google Tasksin API:in. Tämä mahdollistaa ostoslistojen, ruokakomeron sisällön ja reseptien synkronoinnin suoraan käyttäjän Google Tasks -sovellukseen, mikä tekee sovelluksestamme entistä käyttäjäystävällisemmän.**

**Backendimme, joka on toteutettu Pythonilla ja Flaskilla, mahdollistaa kommunikoinnin OpenAI:n API:n kanssa. Tämä API antaa pääsyn laajaan kielimalliin, jota hyödynnämme reseptien automaattisessa luomisessa. Backend-palvelintamme isännöimme RedHatin OpenShift-alustalla.**

### Käyttöskenaariot (~5 min ja 2 käyttöskenaariota)

- Kuvataan monipuolisia ja realistisia käyttötarkoituksia, joissa seurataan kaavaa: Ongelma ilmaantuu -> sovelluksen toiminnallisuus ratkaisee tai auttaa ongelman ratkaisussa, korostaen ruokahävikkiin liittyviä ongelmia

- Yksi pidempi 
- Toinen kuvaa kielen ja monen reseptin generoinnin

1. Kuvaus uuden käyttäjän kokemuksesta sovelluksen kanssa, jossa ilmenee useita eri toiminnallisuuksia, pidemmän tarinan kautta

"Screenplay"



2. Ruotsinkielinen opiskelija järjestää juhlat ja ei ole varma mitä haluaa tehdä ja pyytää useampaa reseptiä joista hän pystyy valitsemaan parhaimman kuuloisen. Hän kuitenkin huomaa että resepti tarvitsee lisää suolaa. Hän editoi reseptiä käsin ja tallentaa sen.

- Visuaalinen osa:
  - Esitellään tilanteen tausta, joko dian tekstin ja havainnoivan kuvan avulla, mahdollisesti yksinkertaisella animaatiolla
  - Kuvataan tilanne livenä, tai dynaamisen kuvasarjan avulla
  - Hyödynnetään oikean sovelluksen kuvankaappausta

1. Asiakas on opiskelija, hänellä on kiire koululle ja hän pyytää eväsreseptiä Kitsainilta. (esitellään perustoiminnot: reseptingenerointi) (Tai jos toteutettu ad hoc reseptin generointi).
2. Ruotsinkielinen opiskelija järjestää juhlat ja ei ole varma mitä haluaa tehdä ja pyytää useampaa reseptiä joista hän pystyy valitsemaan parhaimman kuuloisen. Hän kuitenkin huomaa että resepti tarvitsee lisää suolaa. Hän editoi reseptiä käsin ja tallentaa sen.  
3. Opiskelija tulee kaupasta ruokakassin kanssa, hän lisää kitsain sovellukseen kassin sisällön, seuraavana päivänä hän saa ilmoituksen google tasksista että maito on vanhentumassa. Tämän jälkeen hän suuntaa kitsain sovellukseen ja generoi reseptin jossa hän käyttää vanhentuneen maidon pois. Generoinnin jälkeen hän tarkastelee reseptiä google tasksissa. esitellään että (editoinnit) ja poistamiset synkkaa automaattisesti.

Yhdistettiin nyt TUNIn tiimin kanssa ja he ovat luoneet feed-välilehden.
diat per toiminto (voidaan yhdistää toimintoja samaan diaan ajan säästämiseksi). 1. google tasksiin synkkaaminen koska näin voidaan käyttää kitsainia eri laitteilla (lisääminen, poistaminen, editointi, synkattiin expired date googlen due daten kanssa) 2. Lisättiin ruoka-aineille määrät joita reseptingeneroija voi hyödyntää 3. Reseptin kielen voi muuttaa ja voidaan pyytää useita reseptejä tarvittaessa, 4. paranneltiin openai promptia jotta saataisiin laadukkaampia reseptejä jotka noudattavat pyyntöä.

Käytetyt teknologiat: 30sec
Backend pythonilla ja flaskilla, ja frontend dartilla ja flutterisovelluksena. Tehtiin CI-putki github actionsilla, backlogit ovat githubin projectsissa. 

Käyttöskenaariot: 5min
näyttelijät: Kasper (Santeri, Tuupe, Atte)
kuvaaja: Santeri, Iris

1. Asiakas on opiskelija, hänellä on kiire koululle ja hän pyytää eväsreseptiä Kitsainilta. (esitellään perustoiminnot: reseptingenerointi) (Tai jos toteutettu ad hoc reseptin generointi).
2. Ruotsinkielinen opiskelija järjestää juhlat ja ei ole varma mitä haluaa tehdä ja pyytää useampaa reseptiä joista hän pystyy valitsemaan parhaimman kuuloisen. Hän kuitenkin huomaa että resepti tarvitsee lisää suolaa. Hän editoi reseptiä käsin ja tallentaa sen.  
3. Opiskelija tulee kaupasta ruokakassin kanssa, hän lisää kitsain sovellukseen kassin sisällön, seuraavana päivänä hän saa ilmoituksen google tasksista että maito on vanhentumassa. Tämän jälkeen hän suuntaa kitsain sovellukseen ja generoi reseptin jossa hän käyttää vanhentuneen maidon pois. Generoinnin jälkeen hän tarkastelee reseptiä google tasksissa. esitellään että (editoinnit) ja poistamiset synkkaa automaattisesti.

Mitä ollaan opittu? 1min
- ryhmätyö, flutter, dart, autenttista asiakastapaamiskokemusta, uuden teknologian kanssa työskentely, ja kielimalleihin paremmin tutustuminen, promptaaminen jne, samoja kun jo välidemossa.

_Käsikirjoitus:_

**Nyt kun projektimme on paketissa, haluamme jakaa teille muutaman poiminnan siitä, mitä matkan varrella opimme. Projekti vahvisti käsitystämme ryhmätyön voimasta. Yhdessä oppimamme Flutterin ja Dartin salat auttoivat meitä luomaan käyttäjäystävällisen sovelluksen nopeammin kuin uskoimmekaan. Autenttiset asiakastapaamiset opettivat meille paljon. Samalla pääsimme kokeilemaan uusimpia teknologioita, mikä avarsi näkemyksiämme ja valmisti tuleviin haasteisiin. Sukeltaminen kielimallien maailmaan ja niiden promptaaminen avasi uusia ovia sovelluksemme kehitykselle, erityisesti reseptien generoinnissa. Kiitos, että seurasitte projektiamme! Olemme innoissamme siitä, mitä kaikkea olemme oppineet ja miten voimme hyödyntää näitä taitoja tulevaisuudessa.**

