*** IN TRANSLATION, WIP ***

06.10 14:00 Täpsustame nõudeid

\* - on lahtine - tuleb täpsustada, kas on tarvis/mõtet

# Administrative enivornment(web-site)

## Users in administrative environment

### Master administrator - e.q. Super User's rights:
- Managing the accounts of library employees (add, edit, remove)
- Same rights as regular administrator

### Regular administrator-s rights:
- School management (add, edit, remove)
- Mandatory reading list management (add, edit, remove books)
- Keywords, labels for books(add, edit, remove)
- Android application accounts's management (edit, remove)

## Data held in the system

### Master and regular administrator's information
- E-mail(used for logging in)
- Password(used for logging in, only hash is kept)
- User's real name(to identify account's user)
- Account's type (regular or master administrator)

### School(whose reading list the system contains) information
- School name
- Contact information (eq address, email, mobile nr)
- List of classes
- Mandatory reading lists for each grade

### Book labels/keywords
- Name of the label (probably will use standard keywords from the database)

## Functionality of administrative environment

### Management of administrative accounts (only master administrative)
- Can see list of administrators with their name, e-mail (@mailto link) \* time when last logged in \*
- Add new administrative account: input e-mail address, receive link where user can set password, input real name and create valid account. 
- Remove administrative account.
- Edit administrative account(e-mail, name).
- Change account's type (master or regular administrator)
- At least one master administrative account has to be always present - cannot be removed nor changed to regular administrator account.

### Mandatory reading list management
- List of schools (name, classes, \* contact information, number of mandatory books \*)
- Add school to the list (name of school, add classes, \*contact information\*).
- Change school's information (see previous requirement)
- Remove school from system
- List of classes
- Add classes to school
- Remove classes from school 


### Mandatory reading list management (each class in school)
- Mandatory reading list for each class
- Add book(s) to each grade's reading list
- Remove book(s) from each grade's reading list- 
- \*Copy reading list from one grade to another?\*
- \*Add several books to compulsory reading list at once\*

### Book labels/keywords management
- List of books (book information, assigned labels)
- Add label(s)
- Remove label(s)
- Search books via different parameters (\*title, year, author, label\*)
- Autocomplete in search (automatic recommendations when searching)
- \*Add one or several labels at once for multiple books - for all that search finds. (e.q. label 'it-education' for all Bob Martin's books)\*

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