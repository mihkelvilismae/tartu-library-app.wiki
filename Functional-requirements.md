*** IN TRANSLATION, WIP ***

06.10 14:00 Täpsustame nõudeid

\* - on lahtine - tuleb täpsustada, kas on tarvis/mõtet

# Administratiivne keskkond (veebirakendus)

## Administratiivkeskkonna kasutajad

### Ülemadministraatori konto õigused:
- Haldavad raamatukogutöötajate kontosid (saab neid luua ja kustutada)
- Samuti kõik tavalise administraatori õigused

### Administraatorite kontode õigused:
- Koolide haldus (lisamine, kustutamine, muutmine)
- Kooli kohustusliku kirjanduse haldus (raamatute lisamine, kustutamine, muutmine)
- Raamatute märksõnade haldus (lisamine, kustutamine, muutmine)
- Mobiilirakenduse kasutajakontode haldus (kustutamine, muutmine)

## Süsteemis hoitavad andmed

### Ülem- ja administraatorikontode andmed
- Meiliaadress (kasutatakse sisselogimiseks)
- Parool (kasutatakse sisselogimiseks, hoitakse ainult tagasipööramatut räsi)
- Pärisnimi (konto omaniku hõlpsaks tuvastamiseks)
- Konto tüüp (kas ülem- või tavaadministraator)

### Koolide (mille kohustusliku kirjanduse nimekirja hoimame) andmed
- Kooli nimi
- Kooli kontakandmed
- Nimekiri kooli klassidest
- Nimekiri raamatutest, mis kooli iga klassi kohustuslikku kirjandusse kuulub

### Raamatute märksõnade andmed
- Märksõna nimi (võib-olla saame andmebaasist standardsed märksõnad)

## Administratiivkeskkonna funktsionaalsus

### Administraatorikontode haldamine (ainult ülemadministraator)
- Näeb nimekirja administraatoritest, kus on nende nimi, meiliaadress (@mailto lingina) \*ja viimase sisselogimise aeg.\*
- Saab luua uue administraatorikonto: selleks sisestab meiliaadressi, millele saadetakse link, kus saab määrata parooli, sisestada oma pärisnime ning sellega konto luua.
- Saab administraatorikontosid kustutada.
- Saab muuta administraatorikonto andmeid (nimi, meiliaadress).
- Saab muuta konto tüüpi (ülem- bõi tavaadministraator).
- Vähemalt üks ülemadministraatorikonto peab jääma alles - viimast ei saa kustutada/tavaadministraatoriks tagandada.

### Kohustusliku kirjanduse koolide nimekirja haldamine
- Nimekiri koolidest (kooli nimi, kooli klasside loend \*kooli kontakt, kohustusliku kirjanduse raamatute arv\*).
- Kooli lisamine nimekirja (kooli nimi, võimalus kohe klasse ka sisestada, \*kooli kontakt\*).
- Kooli andmete muutmine (eelmise punkti andmed).
- Kooli süsteemist kustutamine
- Nimekiri kooli klassidest
- Koolile klassi(de) lisamine
- Kooli klassi(de) kustutamine

### Kooli klassi kohustusliku kirjanduse raamatute nimekirja haldamine
- Nimekiri konkreetse klassi kohustuslikust kirjandusest
- Raamatu(te) lisamine klassi kohustusliku kirjanduse nimekirja
- Raamatu(te) eemaldamine klassi kohustusliku kirjanduse nimekirjast
- \*Võimalus klassist klassi raamatute listi kopeerida?\*
- \*Võimalus klassile hulgi kohustusliku kirjanduse raamatuid lisada\*

### Raamatute märksõnade haldamine
- Nimekiri raamatutest (raamatu andmed, raamatule määratud märksõnad)
- Märksõna(de) lisamine
- Märksõna(de) raamatult eemaldamine
- Raamatu leidmiseks otsing erinevate väärtuste (\*pealkiri, aasta, autor, märksõna\*) järgi
- Raamatu otsimisel automaatsed soovitused (autocomplete)
- \*Võimalus lisada märksõna või mitu märksõna korraga paljudele raamatutele - kõigile, mis otsingu tulemusel leitakse (nt märksõna "it-õpetus" kõigile Bob Martini raamatutele)\*

### TODO:
- **Et anda lugemissoovitusi näiteks vanuse ja soo põhjal, oleks tarvis kas suurt kogust lugejate eelistusi (keeruline, vähetõenäoline) või eeldab see töötajate käsitsi n-ö sihtgruppidele raamatute lisamist (a'la 12-14 T - Harry Potter). Kas seda saaks märksõnadega katta (vähem käsitööd raamatukogu töötajatele, vähem segadust)? Ühesõnaga vanuse järgi raamatusoovituste saamise backend läbi arutada**

# Mobiilirakendus

## Rakenduse käivitamine
- Kui varem on rakendust kasutatud, laetakse kasutaja eelistused (kool, raamatute otsimise filtrid jms)

## Oma kohustusliku kirjanduse vaatamine
- Esmalt kooli (ja klassi) valimine. Valik salvestatakse lokaalselt kasutaja telefoni.
- Kui varem vaadatud, laeb automaatselt sama kooli \*(klassi)\* nimekirja
- Kohustusliku kirjanduse raamatute nimekirja kuvamine, lingid raamatute lisainfo lehele

## Lugemissoovitused
- Võimalus leida mõn(dad)e konkreetsete raamatutega sarnaseid teisi raamatuid (baseerub sisestatud märksõnadel, aga ka autoril, žanril jms)
- Võimalus otsida raamatuid, millel on otsitavad märksõnad
- Võimalus otsida soovitatud raamatuid vanusegruppide põhjal (\*eelkooliealine, algkool, põhikool, gümnaasium - nimekiri kooskõlastamisel\*). Otsing baseerub vanuselistel märksõnadel

## Raamatu täpsema informatsiooni vaatamine (nii kohustusliku kirjanduse nimekirjas oleva raamatu kohta, aga ka soovitatud raamatute kohta)
- \*Kuvab raamatu kohta olemasolevat informatsiooni. Täpsed andmed, mida kuvatakse, selguvad kui pääseme andmetele ligi.\*

## Üldised funktsionaalsed nõuded
- Tagasi nupp toimib igal lehel, sealhulgas ei pea päringuid jms uuesti tegema
- Rakendus toetab kümmet enamlevinud mobiiliresolutsiooni (see list kusagilt leida)
- \*Rakendus võiks salvestada kohustusliku kirjanduse nimekirja, täpsema info nende raamatute kohta ja ka mõned lugemissoovitused koos täpsema infoga, kasutaja telefoni, et neid saaks ka ilma võrguta vaadata.\*
- \*Erinevate androidi versioonide toetamine TODO: Konkreetsed versioonid või versioonivahemikud välja tuua ja rakenduse toimivuses veenduda!\*
- \*Rakenduse veateated olukorras, kus nt kasutatakse ilma internetiühenduseta\*
- \*Kas meil on Google Play konto, kuhu rakendus üles laadida, olemas?\*

### TODO:
- Google Play konto, kuhu rakendus laadida?

### TODO (IDEAS):
- Juhul kui me saame raamatu pealkirjad ka inglise keeles, saaksime andmeid tohutult juurde - näiteks inglisekeelseid arvustusi; sarnaste raamatute vihjeid jms veebist otsida.