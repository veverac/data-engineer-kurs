# BrzaKorpa – Organizacija podataka

Podaci su organizovani u tri šeme, prema principima
Medallion arhitekture.

## Raw (Bronze)

Sadrži originalne podatke iz CSV i JSON fajlova.
Ovde čuvamo sve što je stiglo, uključujući duplikate,
nedostajuće vrednosti i ostala iznenađenja koja nam
je BrzaKorpa pripremila.

## Refined (Silver)

Sadrži očišćene dostave, objedinjene zone dostave
i podatke o kurirskim službama.

Uklonjeni su duplikati, negativne cene, nelogične
distance i dostave koje su završene pre nego što
su započete. BrzaKorpa ipak nije izumela vremeplov.

Korigovani su tipovi podataka i izračunato je
trajanje dostave.

## Modeled (Gold)

Sadrži agregirane podatke za poslovnu analizu:

- Broj dostava i ukupnu vrednost porudžbina po danima.
- Broj dostava i procenat kašnjenja po regionima
  i kurirskim službama.

Ovde podaci konačno postaju informacije na osnovu
kojih se mogu donositi poslovne odluke.

## Zaključak

Raw – ono što smo dobili.

Refined – ono što možemo da koristimo.

Modeled – ono što rukovodstvo zapravo želi da vidi,
po mogućstvu bez neprijatnih iznenađenja. Iz dosadašnjeg radnog iskustva, rekao bih da svako neprijatno iznenađenje meni zadaje tonu posla i veliku glavobolju.