# BrzaKorpa – Medallion arhitektura

Ideja je da od gomile podataka dođemo do nečega što zapravo ima smisla.
U tu svrhu koristimo tri sloja – Bronze, Silver i Gold.

## Bronze – organizovani haos

Učitavamo izvorne CSV i JSON fajlove sa podacima o dostavama,
kurirskim službama i zonama dostave.

Dodajemo dve kolone:

- `izvorni_fajl` – odakle je podatak stigao;
- `ucitano_u` – kada je stigao.

Podatke čuvamo u Delta formatu, bez čišćenja.
Vodimo računa da ponovno učitavanje istog fajla ne dovede
do dupliranja podataka.

## Silver – uvođenje reda

Ovde se već bavimo kvalitetom podataka:

- uklanjamo duplikate;
- uklanjamo dostave sa negativnom cenom;
- uklanjamo dostave kod kojih je predaja izvršena pre preuzimanja
  (BrzaKorpa još uvek ne raspolaže tehnologijom putovanja kroz vreme);
- proveravamo tipove podataka;
- izračunavamo trajanje dostave u minutima (`trajanje_min`).

Za naknadno ažuriranje koristimo MERGE, na osnovu `delivery_id`.

## Gold – konačno nešto korisno

Za početak bih izdvojio dve tabele.

### dostave_po_danu

Kolone: `dan`, `broj_dostava`, `ukupna_vrednost`.

**Poslovno pitanje:** Kojim danima imamo najviše dostava
i kako se menja ukupna vrednost porudžbina?

**Granularnost:** Jedan red predstavlja jedan dan.

Dnevni nivo omogućava jednostavno agregiranje na nedeljnom
i mesečnom nivou, kao i povezivanje sa kalendarskom tabelom.
Obrnuti postupak bio bi nešto komplikovaniji, odnosno nemoguć.

### dostave_po_regionu

Kolone: `region`, `sluzba`, `broj_dostava`,
`prosecno_trajanje_min`, `procenat_kasnih`.

**Poslovno pitanje:** Koja kurirska služba najbolje radi
u kom regionu i gde najviše kasni?

**Granularnost:** Jedan red predstavlja jednu kurirsku
službu u jednom regionu.

Ovakva podela omogućava poređenje službi i regiona,
kao i povezivanje sa odgovarajućim šifarnicima
preko jedinstvenih ključeva.

## Zaključak

Bronze čuva ono što smo dobili, Silver ono što možemo
da koristimo, a Gold ono što nas zapravo zanima.

Sve ostalo je pitanje dobre organizacije i izvesne
količine strpljenja.