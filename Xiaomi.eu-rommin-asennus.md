### Huom en ota minkäänlaista vastuuta laitteestasi, noudatat näitä ohjeita omalla vastuulla
1. **Tee Xiaomi tili**
   1. Nykyään Xiaomi lukitsee kaikkien uusien laitteidensa bootloaderin, eli et voi asentaa laitteelle custom rommia (esim. xiaomi.eu rommia) ilman, että avaat tämän lukituksen. Jotta voit avata lukituksen sinulla täytyy ensin olla xiaomille tili (Mi Account). Luo siis tili ensin osoitteessa [en.miui.com](http://en.miui.com).

1. **Täytä tilisi turvallisuustiedot**
   1. Kirjaudu xiaomin foorumeille ja täytä tilisi puuttuvat turvallisuustiedot.

1. **Lähetä lukituksen poistopyyntö (bootloader unlock request)**
   1. Mene sivustolle [http://en.miui.com/unlock/](http://en.miui.com/unlock/) ja pyydä tilillesi lukituksen poistoa. Huomaa, että tämä pyyntö on tilikohtainen, ei laitekohtainen, eli tämän sinun täytyy tehdä vain kerran per käyttäjätili. Kun olet tehnyt tämän, ei sinun tarvitse tätä tehdä enää ikinä. Kun pyydät lukituksen poistoa, ole rehellinen ja kerro miksi haluat poistaa lukituksen. Valehtelu tai copy+paste toiselta keskustelufoorumilta ei ole hyvä juttu ja pahimmassa tapauksessa Xiaomi saattaa jopa hylätä hakemuksesi.
   1. Hakemuksen käsittely saattaa kestää muutamasta minuutista jopa useaan päivään, joten älä saa sydänkohtausta, jos et saa mitään vastausta heiltä heti. Saat ensin kuitenkin vahvistusviestin tästä, jonka jälkeen seuraava viesti pitäisi olla joko hyväksyminen tai hylkääminen. Kun olet saanut hyväksynnän, voit huokaista helpotuksesta, sillä tätä kohtaa ei tarvitse enää käyttäjätililläsi tehdä.

1. **Asenna uusin MIUI versio laitteellesi**
   1. [Siirry](http://en.miui.com/download.html) seuraavaksi lataamaan uusin versio MIUI:sta. Valitse sivuilta ensin laitteesi malli ja sen jälkeen "Flashing Guide" ja sitten "Fastboot Update".
   1. Selaa listalta oma laitteesi ja lataa tiedosto. Suosittelen lataamaan China Developer Version, koska sillä lukituksen poisto toimii varmemmin. Global versiolla (developer tai stable) tämä nykyään pitäisi toimia myös, joten päätös on sinun. Käyttäjät ovat kuitenkin saaneet bootloaderin auki pienemmällä vaivalla asentamalla China Developer version. Minä mukaan lukien.
   1. Seuraa sivulla olevia muita ohjeita ja suorita asennus loppuun.

1. **Avaa bootloader**
   1. Jos laitteessasi bootloader ei ole lukittu (vanhemmat Xiaomin laitteet), voit ohittaa kokonaan tämän vaiheen. Bootloader lukituksen voit tarkistaa [Xiaomi.eu Device List kuvasta](https://xiaomi.eu/community/link-forums/rom-downloads.73/). 
   1. Kirjaudu laitteellasi Mi Accounttiin, jolla haluat avata laitteen bootloaderin
   1. Mene puhelimen asetuksissa seuraavaan polkuun: Settings > About phone, ota kehittäjäasetukset (Developer options) käyttöön napauttamalla 'MIUI version' kohtaa monta kertaa. Tämän jälkeen mene Settings > Additional settings > Developer options > Mi Unlock status, ja lisää Mi Accounttisi ja laitteesi.
      1. Jos laitteesi ilmoittaa 'Can't connect to server', kokeile yhdistää laitteellasi kiinaan VPN-yhteyden avulla ja yritä uudelleen.
   1. Lataa, asenna ja käynnistä unlocker ohjelma PC-tietokoneellasi [täältä](http://en.miui.com/unlock/download_en.html). Kirjaudu sisään Mi Accountillasi ohjelmassa.
   1. Käynnistä laitteesi fastboot-tilaan pitämällä Virtapainiketta ja Äänenvoimakkuus- painiketta pohjassa kunnes Mi-logo ilmestyy näytölle. Päästä Virtapainike irti, mutta pidä vielä Äänenvoimakkuus- painiketta pohjassa, kunnes olet fastboot-tilassa. Tämän jälkeen yhdistä laite tietokoneeseesi.
   1. Seuraa unlocker ohjelmassa ilmestyviä ohjeita ja avaa laitteesi bootloader.
   1. Valmista tuli!
   1. Jos ohjelma kertoo, "binding time is too short", kun yrität avata lukitusta, [kokeile vanhempaa Mi Unlock ohjelmaa](https://drive.google.com/open?id=0B9wtW2KGOf0RYWhLNG9ybWM3OG8).
   1. Jos ohjelma kertoo "binding time less than 72h", laitteesi täytyy olla linkitettynä Mi Account tiliisi vähintään 72 tuntia, ennen kuin voit avata sen bootloaderin.
   1. Käynnistä laite uudelleen.  
[Lähde](https://www.reddit.com/r/Xiaomi/wiki/advanced/bootloader)

1. **Asenna ADB, Fastboot ja Ajurit**
   1. Seuraa [tällä sivustolla](https://forum.xda-developers.com/showthread.php?t=2588979) olevia ohjeita.

1. **Asenna TWRP Recovery**
   1. Lataa tietokoneellesi official TWRP Recovery osoitteesta [https://twrp.me/](https://twrp.me/).  
   1. Mene takaisin laitteesi asetuksiin: Settings > Additional settings > Developer options ja ota USB-vianetsintä (USB-debug) käyttöön.
   1. Jos laitteesi kysyy sallitaanko USB-debugging, valitse "OK".
   1. Ota Fastboot-mode ja/tai OEM-unlock käyttöön, mikäli on.
   1. Avaa tietokoneeltasi se kansio, johon tallensit twrp recovery tiedoston ja nimeä tiedosto uudelleen "twrp.img", jotta se on helpompi kirjoittaa.
   1. Klikkaa tyhjää kohtaa kansiossa ja paina SHIFT+ hiiren oikea painike, jotta tulee valikko esiin jossa lukee avaa komentokehoite tähän.  
   1. Testaa yhteyttä laitteellesi antamalla komento: `adb devices`  
[Linkki kuvaan](https://drive.google.com/open?id=0B4i4ubJjwVJTTnJ0QjV2eVR0RkU)
   1. Jos komentokehotteessa näkyy sarjakoodi ja sen perässä 'unauthorized', tietokoneesi tunnistaa laitteen, mutta joudut hyväksymään laitteessasi olevan pyynnön ottaa komentoja vastaan. Vahvista vain laitteeltasi 'OK' painiketta ja anna komento `adb devices` uudelleen.
   1. Jos komentokehotteessa näkyy nyt sarjakoodi ja sen perässä 'device', voit jatkaa.  
[Linkki kuvaan](https://drive.google.com/file/d/0B4i4ubJjwVJTcHQ2RGpWQm9acVk/view?usp=sharing)
   1. Käynnistä laite takaisin fastboot tilaan jo mainittujen ohjeiden mukaisesti tai antamalla komento: `adb reboot bootloader`, jos laite vain käynnistyy uudelleen, käynnistä laite uudelleen fastboot-tilaan manuaalisesti.
   1. Anna komentokehotteessa komento: `fastboot devices`  
![Fastboot devices](https://www.androidcentral.com/sites/androidcentral.com/files/styles/w680h550/public/postimages/9274/fastboot-devices.jpg)
   1. Jos komentokehote ilmoittaa laitteen sarjakoodin ja sen perässä lukee 'fastboot', voit jatkaa.
   1. Asenna TWRP laitteelle antamalla komento: `fastboot flash recovery twrp.img`  
   1. Tämän jälkeen sinun täytyy käynnistää suoraan twrp recoveryyn kulkematta käyttöjärjestelmän kautta, muuten MIUI:n oma recovery korvaa TWRP recoveryn. Käynnistä laite recoveryyn painamalla Äänenvoimakkuus+ painiketta ja Virtapainiketta samanaikaisesti niin kauan, kuin näet Mi-logon ilmestyvän ruudulle ja sen jälkeen päästä irti Virtapainikkeesta, mutta paina vielä Äänenvoimakkuus+ painiketta niin kauan, kun TWRP recovery ilmestyy. Jos vahingossa joudut käyttöjärjestelmään, joudut asentamaan twrp recoveryn uudelleen edellä mainitun ohjeen mukaisesti.
   1. Jos TWRP recovery kysyy system modificationista jotain, valitse valintaruutu, 'do not show this again' ja pyyhkäise 'Swipe for modifications'.
   1. Muista ottaa varmuuskopio (Backup) koko laitteestasi ja siirrä se tietokoneellesi, mikäli tälle on tarve (huom. laitteesi tiedostot katoaa sisäiseltä tallennustilalta).
   1. Mene Wipe valikkoon ja sieltä Format Data, kirjoita `yes`, jolloin kaikki sisäinen tallennustilasi formatoituu eli poistetaan. Menetät siis kaikki tiedot, mitä laitteen sisäisellä tallennustilalla on. Tämä ei poista SD-kortillasi olevia tiedostoja. Paina näytöllä olevaa kotipainiketta ja valitse `Reboot` ja `Recovery`. Laite täytyy käynnistää uudelleen recoverytilaan. Mikäli tämä painike ei toiminut, tee se käsin käyttäen Äänenvoimakkuus+ ja Virtapainikkeita.
   1. Tässä vaiheessa viimeistään recoveryn pitäisi kysyä 'Keep System Read only?', valitse 'Never show this screen during boot again' ja pyyhkäise 'Swipe to Allow Modifications'.

1. **Xiaomi.eu rommin asentaminen**
   1. Ennen asentamista, varmista, että laitteessasi on vähintään 50% akkua jäljellä, ja että se on latauksessa.
   1. Lataa [Xiaomi.eu rom](https://xiaomi.eu/community/link-forums/rom-downloads.73/).
   1. Vertaa ja tarkista lataamaltasi sivustolta saatua MD5 checksum numeroa lataamasi tiedoston kanssa. Androidille on MD5 checker sovellus tai PC:lle saat ladattua Hashmyfiles nimisen ohjelman, jos numerot eivät täsmää, lataa asennustiedosto uudelleen, sillä se on silloin korruptoitunut. Kun MD5 numerot täsmäävät, on se turvallista asentaa
   1. Siirrä ladattu tiedosto laitteesi juurihakemistoon. Omassa tietokoneessa / Resurssienhallinnassa pitäisi näkyä laitteesi vaikka se on TWRP recoveryssä, sillä se tukee tiedostojen lähettämistä (MTP).
   1. Valitse TWRP Recoveryssä 'Install' ja selaa sieltä 'sdcard' kansio, jossa tiedoston pitäisi olla. Klikkaa tiedostoa ja pyyhkäise sen jälkeen 'Swipe to confirm Flash'.
   1. Odota, kunnes asennus loppuu ja valitse 'Wipe cache/dalvik' > 'Swipe to Wipe' > 'Reboot System'.
   1. Valitse haluatko asentaa TWRP sovelluksen laitteellesi ja asennetaanko se järjestelmäsovelluksena, itse otan nämä valinnat pois ja valitse 'Do not install' ja sen jälkeen 'Reboot'.
   1. Odota, että laite käynnistyy käyttöjärjestelmään. Ensin tulee näkyviin Mi Logo ja sen alle hetken kuluttua valkoinen latausviiva, jonka loputtua käyttöjärjestelmä käynnistyy. Tässä saattaa kestää jopa 20 minuuttia, joten ole kärsivällinen.
   1. Se on siinä! 😄 

1. **Käyttöjärjestelmän päivittäminen**
   1. **Xiaomi.eu:n MIUI 9 versio tuo mukanaan kauan toivotun OTA-päivityksen, jolloin päivitykset tulevat automaattisesti jatkossa, mutta voit ne asentaa myös manuaalisesti allaolevien ohjeiden mukaan**.
   1. Lataa laitteellasi uusi versio [Xiaomi.eu](https://xiaomi.eu/community/link-forums/rom-downloads.73/) sivulta
   1. Vertaa ja tarkista lataamaltasi sivustolta saatua MD5 checksum numeroa lataamasi tiedoston kanssa. Androidille on MD5 checker sovellus tai PC:lle saat ladattua Hashmyfiles nimisen ohjelman, jos numerot eivät täsmää, lataa asennustiedosto uudelleen, sillä se on silloin korruptoitunut. Kun MD5 numerot täsmäävät, on turvallista asentaa päivitys
   1. Avaa Päivittäjäsovellus tai mene Tietoja laitteesta osioon Asetuksissa ja napauta Järjestelmäpäivitykset -painiketta
   1. Oikeasta yläkulmasta paina valikko auki ja valitse 'Valitse päivityspaketti' ja selaa tallentamasi tiedoston polkuun ja valitse tiedosto
   1. Asennusscripti hoitaa loput, joten odottele rauhassa, kunnes olet takaisin käyttöjärjestelmässä
   1. Jos jostain syystä laite vain käynnistyy uudelleen käyttöjärjestelmään tai pelkästään TWRP recoveryyn, eikä asennusta suoriteta automaattisesti, voit tehdä sen manuaalisesti noudattamalla yllämainittujen ohjeiden kohdan **Xiaomi.eu rommin asentaminen** mukaisesti.