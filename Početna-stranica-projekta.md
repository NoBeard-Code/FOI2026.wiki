#  WarehouseFlow – Upravljanje skladištem

## O projektu

WarehouseFlow je informacijski sustav razvijen za upravljanje skladišnim poslovanjem. Projekt je osmišljen s ciljem zamjene papirnatih i nepovezanih evidencija jedinstvenim sustavom koji prati artikle, dobavljače, narudžbe, otpremnice i zalihe. Aplikacija pojednostavljuje organizaciju i daje korisnicima brži i pouzdaniji uvid u stanje skladišta.

## Sažetak

Pristup sustavu ostvaruje se prijavom preko korisničkih podataka dodijeljenih svakom korisniku.

Administrator ima puni pristup svim funkcionalnostima aplikacije. Upravlja korisnicima, artiklima, dobavljačima i narudžbama te prati ključne metrike kroz dashboard. Skladišni radnik koristi aplikaciju za pregled i upravljanje artiklima, praćenje zaliha, unos narudžbi i otpremnica te pregled povijesti promjena zaliha.

## Projektni tim

| Ime i prezime | E-mail adresa (FOI) | JMBAG | GitHub korisničko ime |
|---------------|---------------------|-------|----------------------|
| Ema Mučić | emucic23@foi.hr | 0016164096 | emucic23 |
| Nina Obadić | nobadic23@foi.hr | 0016164299 | nobadic23 |
| Domagoj Vlahek | dvlahek23@foi.hr | 0016165366 | dvlahek23 |
| Sara Krišto | skristo22@foi.hr | 0016162065 |  skristo22 |

## Funkcionalni zahtjevi

| ID | Zahtjev | Nositelj |
|----|---------|----------|
| FZ-01 | Sustav će omogućiti korisniku prijavu u aplikaciju korisničkim imenom i lozinkom | Nina Obadić |
| FZ-02 | Sustav će omogućiti administratoru upravljanje zaposlenicima | Nina Obadić|
| FZ-03 | Sustav će omogućiti korisniku odjavu iz aplikacije | Nina Obadić |
| FZ-04 | Sustav će omogućiti korisniku pregled artikala (s maksimalnim brojem mjesta u skladištu, trenutnom i minimalnom količinom) | Ema Mučić|
| FZ-05 | Sustav će omogućiti korisniku upravljanje artiklima (dodavanje, brisanje i ažuriranje) | Ema Mučić|
| FZ-06 | Sustav će omogućiti korisniku pretraživanje i filtriranje artikala | Ema Mučić |
| FZ-07 | Sustav će omogućiti korisniku pregled dobavljača | Sara Krišto |
| FZ-08 | Sustav će omogućiti korisniku upravljanje dobavljačima (dodavanje, brisanje i ažuriranje) | Sara Krišto|
| FZ-09 | Sustav će omogućiti korisniku pretraživanje i filtriranje dobavljača | Sara Krišto |
| FZ-10 | Sustav će omogućiti korisniku pregled istaknutih artikala čije zalihe su ispod kritičnih razina | Nina Obadić|
| FZ-11 | Sustav će omogućiti korisniku pregled narudžbi | Domagoj Vlahek|
| FZ-12 | Sustav će omogućiti korisniku dodavanje narudžbi | Domagoj Vlahek |
| FZ-13 | Sustav će omogućiti korisniku pregled otpremnica | Domagoj Vlahek|
| FZ-14 | Sustav će omogućiti korisniku dodavanje otpremnica | Domagoj Vlahek|
| FZ-15 | Sustav će omogućiti korisniku automatsko ažuriranje zaliha | Domagoj Vlahek|
| FZ-16 | Sustav će omogućiti korisniku pregled povijesti promjena zaliha određenog artikla | Ema Mučić|
| FZ-17 | Sustav će omogućiti korisniku prikaz statistike s ključnim metrikama (broj artikala, ukupna vrijednost zaliha, top artikli, zadnje narudžbe) |  Sara Krišto |

## Nefunkcionalni zahtjevi

| ID | Zahtjev | 
|----|---------|
| NFZ-01 | Sustav mora omogućiti minimalno vrijeme učenja osnovnih funkcionalnosti | 
| NFZ-02 | Sustav će omogućiti hashiranje lozinki u bazi podataka | 
| NFZ-03 | Sustav će omogućiti zaštitu protiv SQL-injection napada | 
| NFZ-04 | Sustav će imati provjeru nad korisničkim unosom i davati jasne povratne informacije ukoliko dođe do grešaka | 
| NFZ-05 | Sustav će imati jasne poruke o uspješno izvršenim akcijama | 
| NFZ-06 | Sustav će pratiti jednostavan i konzistentan grafički stil | 
| NFZ-07 | Sustav će omogućiti responzivno dohvaćanje podataka iz baze | 
| NFZ-08 | Sustav će biti modularan i jednostavan za proširenje | 
| NFZ-09 | Sustav će biti dostupan na različitim web preglednicima (Chrome, Firefox) | 
