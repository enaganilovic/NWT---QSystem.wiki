Aplikaciji Qsystem (Questioning System) će omogućiti klijentima da prave testiranja u različite svrhe, kao npr. sistem za polaganje testova za vozački ispit, obrazovni sistem za ispite, aplikacije za posao itd. Aplikacija će biti napravljena tako da se može koristiti u različitim djelatnostima, neće zahtijevati visoku informatičku obrazovanost.  
QSistem je aplikacija koja omogućava brzo i efikasno pravljenje, pregledanje i izradu testova. Prednosti ove aplikacije se ogledaju u njenoj dostupnosti na internetu, ukidajući ograničenje pologanja ispita na jednom mjesu, što predstavlja svakako znatnu uštedu vremena. Ovakav sistem testiranja pruža pogodnosti izrade testova za pojedince i grupe,  sa nasumičnim generisanjem pitanja, te olakšava pregled istih. 
Nakon završenog testiranja, osobe koje su polagale testove će moći pristupiti evaluiranom urađenom testu, kako bi uvidjele svoje greške, te kako bi se riješile bilo kakve nedoumice ili spriječile malverzacije.  

###MODUL 1: Registracija i login
Korisnik se može prijaviti na sistem kao administrator ili obični korisnik unoseći šifru i username ukoliko je već registrovan u bazi podataka. Ukoliko korisnik nije registrovan, potrebno je da registraciju izvrši unosom username-a, e-mail adrese, te lozinke.     
Password se čuva kao string u DB. Prvo se hash-ira koristeći SHA-3 algoritam a zatim se pohranjuje u tabelu korisnika.    
Provjeru autentičnosti korisnika vršimo tako što dobijemo password string iz prijave korisnika, zatim provjeravamo DB za uneseni username, dobijemo korisnika iz DB, nađemo password salt povezan sa tim korisnikom, kombinujemo password string i salt za generisanje hash-a, zatim konačno uporedimo generisan hash sa DB verzijom i ako su isti utvrdimo autentičnost ako ne obavjestimo o nevažećoj prijavi.


###MODUL 2: Korisnički modul 

Svi prijavljeni korisnici imati će iste privilegije. Svaki korisnik moći će da vrši manipulaciju nad grupama i testovima. Pristupanjem modulu za testove, korisnik može da vrši izradu testa, modifikovanje postojućeg testa koji je izradio, pristupanje polaganju testa te pretraživanje testova. 
Svaki korisnik će takođe moći da pristupi manipulaciji nad grupama. Grupe se mogu kreirati, modifikovati i brisati. Grupa će da sadrže korisnike koji pristupaju polaganju testova iz iste oblasti. Kako bi korisnik mogao da se prijavi za polaganje testa, mora da bude u grupi koja je vezana za isti.

###MODUL 3: Admin modul
Kreiranje testa  
Izmjena testa  
Brisanje testa  
Pretraga testa  

###MODUL 4: Feed modul
  
Svi prijavljeni korisnici mogu pristupiti news feed-u na početnoj stranici.
Na neews feed-u će korisnik moći da pregleda zahtjeve drugih korisnika, za polaganje testa koji je isti napravio. Vlasnik testa može da odbije ili prihvati zahtjev. Tada korisnik, koji je uputio zahtjev za polaganje testa, na svom news feed-u dobija obavještenje da li je zahtjev odbijen ili prihvaćen. Ukoliko korisnik prilikom prijave za izradu testa primjeti da ne postoji grupa vezana za isti, on vlasniku testa šalje obavještenje da napravi i grupu. To obavještenje takođe se pojavljuje u vidu notifikacije na news feed-u vlasnika testa.


###MODUL 5: Polaganje testa  
  
Izrada testova će biti omogućena na posebnom modulu koji je namjenjen za to. Korisnik, kome je odobreno polaganje testa, pristupa izradi istog u tačno predviđeno vrijeme za to. Test se polaže uz veremensko ograničenje po principu multiple choice odgovora. Nakon isteka predviđenog vremena, ukoliko korisnik nije proslijedio odgovore, to će biti učinjeno automatski. Korisnik u svakom trenutku ima uvid u preostalo vrijeme za polaganje testa.Nakon što je vrijeme isteklo, korisnik biva obavješten o rezultatima polaganog testa, dobija uvid u tačne odgovore, kako bi se spriječile malverzacije i omogućen mu je pregled rang liste svih korisnika koji su pristupili testu.