
# Loppudemo

## Ideoita/ajatuksia demon toteukseen liittyen

- Halutaanko että videon tunnelma on enemmän mainos, meemi, esitelmä vai vlogi?
- Varataan video studio DK118 editointia/äänitystä varten?
- Call to action lopussa, missä voidaan mahdollisesti kertoa milloin sovellusta on voi kokeilla
- Oletetaanko että katsojat ovat nähneet välidemon? Jos oletetaan näin, niin voidaan olla korostamatta jo näytettyjä toimintoja.
- Korostetaan sopivassa määrin käyttäjän saavaa hyötyä sovelluksesta, ja ongelmia minkä sovellus ratkaisee

### Avauskohtaus (~30s)



Esitellään mitä ollaan tehty sitten viime demon. 2min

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
- ryhmätyö, flutter, dart, autenttista asiakastapaamiskokemusta, samoja kun jo välidemossa.

