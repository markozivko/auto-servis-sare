# Auto servis Šare

Moderna, responzivna web-stranica za Auto servis Šare na zagrebačkom Črnomercu. Izrađena je u čistom **HTML-u, CSS-u i JavaScriptu**, bez frameworka, instalacije paketa i procesa izgradnje.

[GitHub repozitorij](https://github.com/markozivko/auto-servis-sare) · [Postojeća stranica — izvor sadržaja](https://www.opel-sare.hr/)

## Trenutačno stanje

Stranica je dostupna na hrvatskom i engleskom jeziku, uz izbor **HR | EN** u zaglavlju. Cjenik prikazuje aktualne cijene pet općih servisnih usluga i omogućuje preuzimanje cijelog cjenika kao PNG slike, a obrazac priprema e-mail koji korisnik pregledava i sam šalje iz svoje e-mail aplikacije. Automatsko slanje upita i rezervacija termina nisu implementirani.

Stranica sadrži:

- Naslovnu sekciju s pozivom na dogovor servisa.
- Pregled šest kategorija usluga s proširivim opisima.
- Interaktivni automobil s četiri dijela i povezanim upitima za servis.
- Interaktivni vodič „Što treba vašem autu?” koji priprema opis upita.
- Cjenik općih servisnih usluga s cijenama i preuzimanjem cijelog dokumenta, uključujući vulkanizaciju.
- Predstavljanje servisa i korake za dogovor dolaska.
- Česta pitanja, kontaktne podatke i radno vrijeme.
- Ugrađenu Google kartu i poveznicu za upute za dolazak.
- Načine plaćanja ispod karte: gotovina, kartice, virman, rate i jednokratno plaćanje.
- Obrazac za pripremu upita i obavijest o privatnosti.
- Mobilni izbornik i prikaz prilagođen mobitelima, tabletima i računalima.

## Lokalno pokretanje

Potreban je Python 3. U terminalu, iz glavnog foldera projekta, pokrenite:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Otvorite **[http://127.0.0.1:8000](http://127.0.0.1:8000)**. Poslužitelj zaustavite tipkama `Ctrl+C` u istom terminalu. Naredba služi za lokalni pregled na vašem računalu.

Engleska verzija dostupna je na **[http://127.0.0.1:8000/en/](http://127.0.0.1:8000/en/)**. Oba jezika mogu se otvoriti izravno ili preko izbora jezika u zaglavlju.

Za preuzimanje projekta na drugo računalo, uz instaliran Git:

```sh
git clone https://github.com/markozivko/auto-servis-sare.git
cd auto-servis-sare
```

Zatim pokrenite lokalni poslužitelj prethodnom naredbom. Nisu potrebni `npm install` ni build naredbe.

## Struktura projekta

| Datoteka ili folder                  | Namjena                                                                                         |
| ------------------------------------ | ----------------------------------------------------------------------------------------------- |
| [`index.html`](index.html)           | Hrvatski sadržaj, cjenik, karta, obrazac i dijalozi.                                            |
| [`en/index.html`](en/index.html)     | Engleski sadržaj, cjenik, karta, obrazac i dijalozi.                                            |
| [`styles.css`](styles.css)           | Zajedničke boje, tipografija, raspored i responzivni prikaz za oba jezika.                      |
| [`app.js`](app.js)                   | Zajednički mobilni izbornik, vodič, dijalozi, HR/EN poruke, validacija i priprema e-mail upita. |
| [`assets/`](assets/)                 | Fotografije, ikona stranice, lokalni fontovi i njihove licence.                                 |
| [`qa-preview.html`](qa-preview.html) | Razvojni alat za provjeru širina prikaza, obrasca i vodiča na oba jezika.                       |
| [`.gitignore`](.gitignore)           | Pravila za izostavljanje lokalnih i pomoćnih datoteka iz Gita.                                  |
| [`README.md`](README.md)             | Upute za pokretanje, održavanje i objavu.                                                       |

## Jezici i prijevodi

Hrvatski je zadani jezik na osnovnoj adresi, a engleski se otvara na putanji `en/`. Izbor **HR | EN** koristi relativne poveznice na konkretne `index.html` datoteke, pa radi i bez JavaScripta te pri izravnom otvaranju lokalne datoteke (`file://`) u Braveu i drugim preglednicima. Poveznice na mapu poput `en/` u tom slučaju mogu prikazati popis datoteka umjesto stranice. Nema automatskog prepoznavanja jezika preglednika, preusmjeravanja ni spremanja jezika u `localStorage`. Kada je otvorena poveznica na sekciju, JavaScript prenosi njezin hash pri promjeni jezika.

Vidljivi sadržaj nalazi se u dvije HTML datoteke koje treba održavati zajedno. Fotografije, fontovi, `styles.css` i `app.js` zajednički su. Dinamične poruke, uključujući poruke validacije, stanje mobilnog izbornika, potvrdu kopiranja te predložak i predmet e-maila, nalaze se u HR/EN rječniku u `app.js`; jezik se bira prema atributu `lang` dokumenta.

Vrijednosti usluga u atributima `data-service` i `value` ostaju iste na oba jezika: `mechanics`, `engine`, `brakes`, `diagnostics`, `electrics`, `tyres`, `air-conditioning`, `inspection` i `other`. Prevodi se tekst opcije koji korisnik vidi, a taj se tekst koristi i u pripremljenom e-mailu. Korisnikov vlastiti unos ne prevodi se.

## Kako funkcionira obrazac

1. Korisnik otvara obrazac gumbom **„Dogovori servis”**, **„Zatraži procjenu”** ili upitom iz pojedine usluge.
2. Unosi ime i prezime, e-mail, obavezan broj telefona, uslugu i opis upita. Marka i model vozila te broj šasije (VIN) nisu obavezni. Napomena uz VIN objašnjava da pomaže pri identifikaciji vozila i odabiru dijelova; ako je unesen, uključuje se u nacrt e-maila.
3. Klik na **„Pripremi e-mail”** provjerava obavezna polja i format e-mail adrese te prikazuje nacrt poruke. Upit u tom trenutku još nije poslan.
4. Korisnik može urediti podatke, kopirati tekst ili odabrati **„Otvori e-mail aplikaciju”**.
5. Poveznica `mailto:` otvara nacrt za `auto-servis@opel-sare.hr` u aplikaciji koju je korisnik postavio za e-poštu. Korisnik ondje šalje poruku, a termin dogovara izravno sa servisom.

Ako otvaranje e-mail aplikacije nije postavljeno, korisnik može kopirati tekst u svoj e-mail. Ako automatsko kopiranje nije dostupno, tekst se označava za ručno kopiranje.

Obrazac nema backend, bazu podataka ni povezivanje s kalendarom. Podatke ne sprema u `localStorage` i ne šalje ih poslužitelju stranice. Za izravno slanje s weba potrebno je naknadno povezati servis za slanje e-pošte ili backend.

## Interaktivni automobil

Sekcija `#vas-auto`, između usluga i vodiča, prikazuje ilustrirani automobil s
četiri gumba: motor, kočnice, gume i klima. Odabir prikazuje kratak opis i
popis stavki pregleda. Gumb za upit otvara postojeći obrazac s odgovarajućom
uslugom, uz očuvanje korisnikovih unosa. Motor (`engine`) i kočnice (`brakes`)
imaju zasebne opcije, pa se razlikuju i u predmetu i sadržaju e-maila.

Odabrana usluga prilagođava naslov, uvod, uputu uz opis te dva neobavezna
polja: razlog dolaska i dodatni podatak. Za motor to je kilometraža, za gume
dimenzija, a za kočnice i klimu okolnosti u kojima se poteškoća javlja. Isto
prilagođavanje radi pri ručnoj promjeni usluge. Tekstovi su u
`translations.hr.serviceForms` i `translations.en.serviceForms` u `app.js`.

Kontakt, vozilo i vlastiti opis ostaju sačuvani. Dodatni odgovori pamte se
zasebno po usluzi samo u memoriji otvorene stranice. U nacrt ulaze isključivo
odgovori trenutačne usluge. Povratak iz nacrta čuva odabire; reset ih briše.
Novi sažetak iz vodiča uklanja ranije dodatne odgovore za tu uslugu.

Tekstovi i oznake nalaze se u `index.html` i `en/index.html`, a ponašanje u
`app.js`. Zajednički vizual `assets/car-explorer-x5.png` generirani je render
srebrnog SUV-a nalik BMW-u X5, s prozirnom pozadinom. Manja inačica
`assets/car-explorer-x5-small.png` učitava se preko `srcset` na manjim prikazima.
Izrađen je ugrađenim alatom `image_gen`; izvorni prompt nalazi se u
`assets/car-explorer-x5.prompt.txt`. Vizual nije fotografija vozila servisa ni
tehnička shema određenog modela.

Prikaz je prilagođen manjim ekranima; oznake se mogu odabrati i tipkovnicom.
Sekcija se prikazuje nakon učitavanja JavaScripta. Pri zamjeni vizuala treba
uskladiti postotne položaje oznaka u obje HTML datoteke.

Za provjeru odaberite sva četiri dijela na oba jezika, otvorite pripadajući
upit i provjerite odabranu uslugu. Provjerite prikaz na mobitelu i prolaz
gumbima tipkovnicom.

## Vodič „Što treba vašem autu?”

Vodič u sekciji `#vodic` pomaže posjetitelju odabrati uslugu i opisati razlog dolaska:

1. Korisnik odabire jednu od četiri situacije: klima slabo hladi, priprema za tehnički, redovni servis ili nije siguran.
2. Odgovara na jedno dodatno pitanje i odmah vidi tekst koji će se dodati u upit. Gumb **„Promijeni situaciju”** vraća ga na početak.
3. **„Nastavi na upit”** otvara postojeći obrazac s odabranom uslugom i pripremljenim opisom. Korisnik ga može dopuniti prije pripreme e-maila.

Vodič zadržava već uneseno ime, kontakt, vozilo i vlastiti opis. Ponovljeni prijenos istog odgovora ne dodaje isti sažetak dvaput. Novi odabir zamjenjuje prethodni neizmijenjeni automatski sažetak. Ako je korisnik taj sažetak ručno izmijenio, vodič prije nastavka nudi izbor: zadržati postojeći opis ili cijeli opis zamijeniti novim sažetkom. Time se izbjegava dodavanje proturječnih opisa. Ako opis i novi sažetak zajedno prelaze ograničenje polja, vodič prikazuje poruku bez promjene postojećeg upita.

Vodič usmjerava prema servisnoj usluzi; ne postavlja dijagnozu, ne procjenjuje cijenu i ne rezervira termin. Slanje ostaje isto: korisnik pregledava nacrt i sam šalje e-mail iz svoje aplikacije. Nema dodatnog servisa, baze podataka ili vanjskih zahtjeva za rad vodiča. Vodič i njegove poveznice prikazuju se nakon učitavanja JavaScripta.

Naslovi kartica, uvod i gumbi prevode se u `index.html` i `en/index.html`. Dodatna pitanja, odgovori, automatski opisi i poruke uređuju se u `translations.hr.guide` i `translations.en.guide` u `app.js`. Oba jezika treba održavati zajedno. Ključevi situacija u `data-guide-situation` moraju odgovarati ključevima u `guide.situations`; vrijednost `service` mora odgovarati postojećoj opciji obrasca. Trenutačno se koriste:

| Situacija     | Vrijednost usluge  |
| ------------- | ------------------ |
| `climate`     | `air-conditioning` |
| `inspection`  | `inspection`       |
| `maintenance` | `mechanics`        |
| `unsure`      | `other`            |

## Uređivanje sadržaja

### Cjenik

Odjeljak `#cjenik` u `index.html` i `en/index.html` prikazuje svih pet stavki iz odjeljka „Opće servisne usluge” dostavljenog cjenika: osnovne radove (55 €/sat), složene radove (60 €/sat), specijalističke radove na motoru (65 €/sat), kompjutersku dijagnostiku (55 €/sat) i pregled vozila (55 €). Uz prve tri stavke prikazan je puni opis radova. Cijene uključuju PDV, a cjenik se primjenjuje od 1. 10. 2026.

Gumb **„Preuzmi cijeli cjenik”** / **„Download full price list”** koristi običnu poveznicu s atributom `download` na `assets/cjenik-auto-servis-sare.png`. Slika je izvorni dostavljeni dokument, uključuje vulkanizaciju i oba stupca cijena te je na hrvatskom i u engleskoj verziji weba. Preuzimanje radi bez JavaScripta. Gumb za procjenu i dalje otvara obrazac za ostale usluge.

Pri promjeni cijena zamijenite PNG dokument, uskladite iznose u ćelijama `price-value`, opise, jedinice, datum primjene i poreznu napomenu u obje HTML datoteke. Tablica prikazuje „Aktualnu cijenu” i „Baznu cijenu” od 10. 9. 2026. iz izvornog dokumenta. Za svih pet općih usluga iznosi su jednaki u oba stupca. Na mobitelu se par cijena prikazuje ispod naziva i opisa usluge.

### Kontaktni podaci

Adresa, telefon i radno vrijeme uređuju se u `index.html` i `en/index.html`. Pri promjeni provjerite sve njihove pojave na oba jezika, uključujući poveznice `tel:` i `mailto:`, česta pitanja i obavijest o privatnosti. Adresa primatelja pripremljenog e-maila postavljena je i u `app.js`.

### Google karta

Kontakt sadrži Google Maps `iframe` za **Auto servis Šare, Črnomerec 35, Zagreb**. Karta se učitava odgođeno (`loading="lazy"`); ova implementacija ne zahtijeva API ključ ni dodatnu JavaScript biblioteku.

- Google CID lokacije: `3651087283997827513`.
- Koordinate za upute za dolazak: `45.8172058,15.9369876`.
- Pri promjeni lokacije u obje HTML datoteke ažurirajte ugrađenu kartu, poveznicu na profil i poveznicu „Upute za dolazak” / „Get directions”.

Google karta zahtijeva internetsku vezu i povezuje preglednik s Googleom. Fotografije i fontovi učitavaju se lokalno iz projekta. Stranica nema vlastitu analitiku ni marketinške skripte; Google integracija opisana je u obavijesti o privatnosti.

### Načini plaćanja

Odjeljak `#placanje` nalazi se neposredno ispod Google karte, prije podnožja. Na oba jezika prikazuje podatke s dostavljene slike: gotovinu, kreditne kartice i virman; Visa (Amex) na 2–12 rata te PBZ i ZABA na rate; jednokratno plaćanje karticama Diners, Visa, Master i Maestro. Sadržaj je uvijek vidljiv, u tri stupca na većim ekranima i jednom na mobitelu. Promjene uvjeta plaćanja uskladite u obje HTML datoteke.

## Dizajn i resursi

Dizajn kombinira antracitnu i žutu paletu, veliki automobilski vizual, pregledne usluge i fotografije servisa. Za naslove se koristi **Barlow Condensed**, a za tekst **Manrope**. Oba fonta pohranjena su lokalno, zajedno s pripadajućim licencama:

- [Barlow Condensed — OFL licenca](assets/BarlowCondensed-LICENSE.txt)
- [Manrope — OFL licenca](assets/Manrope-LICENSE.txt)

Primijenjene dizajnerske smjernice: [Anthropic frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) i [Vercel web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines).

| Fotografija             | Namjena i izvor                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `opel-grandland.jpg`    | Naslovna fotografija vozila — [izvor](https://www.opel-sare.hr/wp-content/uploads/2025/02/Grandland-1.jpg).      |
| `mehanika.jpg`          | Mehaničar u radionici — [izvor](https://www.opel-sare.hr/wp-content/uploads/2018/05/Mehanika1-800x490.jpg).      |
| `servis-eksterijer.jpg` | Ulaz u servis na Črnomercu 35 — [izvor](https://www.opel-sare.hr/wp-content/uploads/2018/05/Front1-800x490.jpg). |

`opel-astra.webp`, `radionica.jpg` i `logo-original.png` pohranjeni su kao reference za daljnji razvoj; trenutačna stranica ih ne učitava. Fotografije su preuzete s postojećeg weba za prijedlog redizajna i nisu nove snimke servisa. Izvorni dostavljeni logotip ostaje u `assets/logo-sare.jpg` i koristi se kao ikona kartice. Zaglavlje i podnožje na oba jezika koriste `assets/logo-sare-dark.png`: varijantu s bijelim slovima i žutim obrisom automobila, pripremljenu ugrađenim alatom imagegen. PNG ima crnu podlogu koja se u prikazu uklapa u tamnu pozadinu pomoću `mix-blend-mode: screen`; sama datoteka nije prozirna. Ne koristiti tu varijantu na svijetloj podlozi. Prompt je spremljen u `assets/logo-sare-dark-prompt.txt`.

## Provjera nakon izmjena

Uz pokrenut lokalni poslužitelj otvorite [qa-preview.html](http://127.0.0.1:8000/qa-preview.html). Izbornik **„Jezik pregleda”** otvara hrvatsku ili englesku stranicu. Alat provjerava horizontalno prelijevanje na širinama **320, 375, 390, 768, 1000, 1024, 1440 i 1920 px**, oznaku jezika dokumenta te učitavanje fontova i slika. Gumbi sa širinama služe za ručni pregled.

Gumb **„Provjeri oba jezika, obrasce, vodič i automobil”** redom provjerava obje verzije i zadržava rezultate odvojeno za HR i EN. **„Provjeri trenutačni obrazac, vodič i automobil”** provjerava samo trenutačno otvoreni jezik. Provjera obrasca koristi izmišljene podatke i obuhvaća:

- Odabir svih devet opcija usluga preko gumba na stranici.
- Obavezna polja i neispravnu e-mail adresu, uz poruke na odabranom jeziku.
- Prevedeni predmet, predložak i naziv odabrane usluge u nacrtu.
- Uklanjanje rubnih razmaka i očuvanje izvornog korisničkog teksta, hrvatskih znakova i prijeloma redaka.
- Uređivanje nacrta i odbijanje poruke koja sadrži samo razmake.

Provjera vodiča obuhvaća sve četiri situacije i sve ponuđene odgovore, obavezan odabir odgovora, povratak i fokus tipkovnice, prijevode i odabranu uslugu, očuvanje vlastitog unosa, uklanjanje starih pogrešaka, ponovljene prijenose i promjenu situacije. Provjerava obje odluke kada je prethodni sažetak ručno izmijenjen, ponovno otvaranje obrasca nakon nacrta, zaštitu od predugačkog opisa te drugi korak vodiča na širinama **320, 390, 768 i 1440 px**. Nakon provjere brišu se testni unosi iz obrasca.

Provjera automobila obuhvaća četiri prilagođena obrasca, odvojene upite za motor i kočnice, prijenos dodatnih odgovora u nacrt, očuvanje korisnikovih unosa i odgovora pri povratku, promjenu usluge, neobavezna polja, reset te prijelaz iz vodiča. Obrasci se provjeravaju na širinama **320, 390, 768 i 1440 px**.

Alat ne otvara e-mail aplikaciju, ne šalje e-poštu i ne kopira tekst u međuspremnik. Ručno na oba jezika provjerite mobilni izbornik, čitljivost cjenika, Google kartu, poveznice, prebacivanje jezika iz pojedine sekcije, prolaz vodičem samo tipkovnicom, poruku nakon kopiranja i zatvaranje dijaloga tipkom `Escape`. Razvojni pregled ne zamjenjuje provjeru na stvarnom telefonu. Nakon budućih izmjena provjere treba ponoviti.

## Rad s GitHubom

Projekt koristi granu `main` i remote `origin` s adresom `https://github.com/markozivko/auto-servis-sare.git`. Za spremanje novih izmjena, iz glavnog foldera projekta:

```sh
git status
git diff
git add .
git diff --cached
git commit -m "Opis napravljenih izmjena"
git push
```

`git diff` prikazuje izmjene praćenih datoteka, a `git diff --cached` sadržaj pripremljen za commit, uključujući nove dodane datoteke. Commit sprema verziju lokalno; push je šalje na GitHub. `git init` i `git remote add` ne ponavljaju se za svaku izmjenu.

`.gitignore` izostavlja `.DS_Store`, `.env`, `.env.*` i `*.log`. Iznimka `!.env.example` omogućuje praćenje predloška konfiguracije ako se naknadno doda. Trenutačna stranica ne zahtijeva `.env` datoteku.

## Objava web-stranice

Projekt se može posluživati kao statička stranica: na hosting se prenose `index.html`, cijeli folder `en/`, `styles.css`, `app.js` i potrebni resursi iz `assets/`, uz očuvanje njihove strukture. Nema build koraka. Za javni web koristite HTTPS.

Oznake `canonical`, `hreflang="hr"`, `hreflang="en"` i `hreflang="x-default"` u obje HTML datoteke koriste baznu adresu projekta `https://markozivko.github.io/auto-servis-sare/`, s engleskom verzijom na `en/`. Kada se promijeni hosting ili domena, ažurirajte sve te apsolutne adrese u obje datoteke tako da upućuju na stvarne javne adrese. Hrvatski ostaje zadana verzija (`x-default`).

`qa-preview.html` može ostati u izvornom repozitoriju kao razvojni alat, ali ga izostavite iz datoteka objavljenog weba. `.gitignore` ne upravlja objavom na hosting.

Samo slanje koda na GitHub ne postavlja hosting. Hosting i domenu treba konfigurirati zasebno; budući automatski deploy može povezati objavu s GitHub promjenama.

Prije javne objave ostaje potvrditi:

- Poslovne i kontaktne podatke, radno vrijeme i aktualne usluge.
- Aktualnost dostavljenog cjenika i načine plaćanja.
- Prava korištenja fotografija i oznaka.
- Željeni način zaprimanja upita i konačni tekst obavijesti o privatnosti.
- Prikaz na stvarnom telefonu te otvaranje pripremljenog upita u e-mail aplikaciji.

## Izvor poslovnih podataka

Sadržaj redizajna temelji se na [postojećoj službenoj stranici](https://www.opel-sare.hr/), pregledanoj 6. listopada 2026. Preuzeti podaci uključuju poslovanje od 1994., specijalizaciju za Opel, brzi servis i nabavu dijelova za druge marke, adresu Črnomerec 35 u Zagrebu, telefon `01 3700 174`, e-mail `auto-servis@opel-sare.hr` te radno vrijeme ponedjeljak–petak 08:00–16:00.

Dodatni izvori opisa usluga: [dijagnostika](https://www.opel-sare.hr/?p=1621), [servis klime](https://www.opel-sare.hr/?p=1601) i [poliranje farova](https://www.opel-sare.hr/?p=1616). Specijalizacija za Opel ne predstavlja tvrdnju o statusu ovlaštenog servisa.
