(Tema: Baza podataka naucnih radova)
(napomena: kada navodim "baza" misli se na aplikaciju o bazi podataka naucnih radova)

1. Iz kojih sve naucnih oblasti ce se pohranjivati naucni radovi u bazi?
2. Da li se pravi posebna razlika izmedju grana jedne nauke, pri pohrani naucnih radova (npr. da li radovi iz eksperimentalne fizike i teorijske spadaju u jednu grupu - radovi iz fizike, ili je potrebno pohranjivati ih u dvije odvojene grupe)?
3. Koje podatke o naucnom radu zelite unijeti u bazu?
4. Koje podatke o radu ocekujete dobavljati iz baze?
5. Postoje li neke funkcionalnosti koje zelite da ispunjava baza (npr. sortiranje - po kom poretku, ispis u odredjenom formatu, trazenje po kljucnoj rijeci, citanje...)? Tacnije, koje sve mogucnosti ocekujete da baza pruza?
6. Koji format/izgled ispisa podataka iz baze preferirate ( npr. razmaci, velika/mala slova, redni brojevi, sortiran ispis - po kojoj osnovi, boje...)?
7. Koja su ovlastenja osobe sa pristupom bazi podataka, sta ona smije a sta ne smije da radi na bazi? Ko je sve u mogucnosti pristupati i rukovati nad bazom? Da li svako ko pristupa bazi ima ista prava pristupa ili su ta prava raspodijeljena i kako?
8. Postoje li neke bitne razlike u osobinama nekih naucnih radova po kojima biste ih posebno grupisali (npr. grupisanje po autoru, po godini izdavanja, naucnoj oblasti...)?
9. Zelite li naucne radove grupisati u posebne skupine po formatu (npr da se u bazi razlikuju knjige od nekog konkretnog izvjestaja o istrazivanju)?
10. Da li podaci koji se unose u bazu moraju zadovoljavati neka ogranicenja?
11. Koje sve mogucnosti pretrage baze ocekujete? Koji bi bili izdvojeni kriterij pretrage pri dobavljanju podataka?
12. Kakav vizualni prikaz aplikacije zelite? Mozete li poblize opisati izglede prozora, raspored opcija i sl? 
13. Imate li neke posebne zahtjeve koje ocekujete od napravljene aplikacije, a da ih nismo prethodno obradili?
14. Koji naziv aplikacije zelite?
15. Postoje li razlicite kategorije ljudi koji objavljuju naucne radove?
16. Pri pravljenju usera za bazu, koje podatke je neophodno unijeti? Postoje li posebne kategorije profila sa pristupom bazi i po čemu se oni razlikuju (po čemu im se ovlasti rukovodjenja bazom razlikuju)? Postoje li restrikcije za password? Da li je moguce naknadno izmjenjivati password ili username?
17. Zelite li da postoji mogucnost brisanja ili naknadne izmjene podataka o nekom radu? Ako da, ko ima pravo to da izvrsi (na koji nacin ce njegov profil/user biti oznacen)?
18. Da li je moguce davati recenzije za naucni rad, i ako jeste, u kojem opsegu se krecu ocjene? Koji useri imaju pravo to ciniti?
19. Zelite li da aplikacija posjeduje pretrazivac baze podataka, sa ili bez filtera? Ako je odgovor sa filterom potvrdan, po cemu se pretrazivanje baze moze filtrirati?
20. Da li zelite da aplikacija nudi "Help" dugme, ako da, za koju sve njenu funkcionalnost se treba nuditi pomoc?

Odgovori:
1. Radi se o naucnim radovima iz oblasti Matematike, Fizike, Hemije, Biologije, Geografije i Historije.
2. Nije potrebno odvajati ih po grupama
3. Ime i prezime autora, univerzitet, datum objave, sazetak rada, sadrzaj rada, recenzije i imena ljudi koji su dali recenzije, naslovna slika.
4. Sve koji su navedeni u prethodnom odgovoru.
5. Sortiranje naucnih radova u jednoj oblasti se treba moci uraditi po abecednom poretnu prezimena autora, po abecednom poretku naziva rada i po datumu objavljivanja. Treba implementirati i pretragu po ključnoj riječi.
6. To je na vama da odredite, želimo što profesionalniji prikaz stručnog rada.
7. Gost je neprijavljeni korisnik koji moze pristupiti aplikaciji i citati naucne radove. Prijavljeni korisnik pored toga moze i objavljivati radove, pregledati svoj profil tj. naucne radove koje je objavio te brisati iste.
8. Pitanje je vec odgovoreno vezano za sortiranje
9. Sve su naučni radovi, nema potrebe grupisati ih po formatu.
10.Svaki rad mora imati barem dvije reference, svaki rad mora posjedovati sazetak do 100 riječi. Svaki rad mora imati naslovnu fotografiju.
11. Standardna pretraga je ta gdje korisnik ide na naslovnu stranu gdje odabere oblast i zatim bira naucni rad koji zeli da procita. Pored toga treba biti omogucena pretraga po nazivu rada i autora.
12. Ovo je na vama da odlučite. Želimo da aplikacija bude što jednostavnija za upotrebu korisnicima i preglednija. Očigledne su opcije registracija, prijava, naslovna stranica, help, about, objavi rad, pretraga...
13. Želimo mogućnost pritanja jednog naučnog rada.
14. To možete osmisliti vi.
15. Korisnici sa objavljenim barem jednim naucnim radom se smatraju naucnicima.
16. Informacije za korisnika su: ime, prezime, email, password, univerzitet na kojem radi/studira, biografija korisnika(opcionalno). Restrikcija za password je da bude  minimalno 8 karaktera.
17. Brisanje je dozvoljeno. Izmjena podataka nije dozvoljena jer se naucni radovi ne mogu mijenjati.
18. Moguće je ostavljati komentare na rad ali samo ako je korisnik prijavljen, recenzije mogu ostaviti samo naucnici. Komentari i recenzije se prikazuju odvojeno.
19. Dovoljan je search na vec navedeni nacin.
20. Help stranicu osmislite sami, uglavnom treba da pomogne korisniku i da objasni kako da koristi aplikaciju.

Aplikacija treba podrzavati engleski i bosanski jezik. Naucni radovi se ne prevode.