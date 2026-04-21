# Financial Harmony — Failu pārskats

Šis projekts izmanto **Symfony + Doctrine MongoDB ODM** un demonstrē finanšu API ar šifrētiem laukiem MongoDB datubāzē.

## Mērķis

Šis README palīdz ātri saprast, ko dara galvenie faili:

- `src/Controller/FinancialController.php`
- `src/Service/FinancialService.php`
- `src/Document/Account.php`
- `src/Document/Transaction.php`
- `config/packages/doctrine_mongodb.yaml`

---

## Arhitektūra īsumā

Pieprasījuma plūsma:

1. Klients sūta HTTP pieprasījumu uz API endpointu.
2. `FinancialController` pieņem pieprasījumu un validē ievades pamatdatus.
3. `FinancialController` izsauc `FinancialService`.
4. `FinancialService` izmanto `DocumentManager`, lai strādātu ar `Account` un `Transaction` dokumentiem.
5. Doctrine ODM konfigurācija no `doctrine_mongodb.yaml` nosaka savienojumu, mapēšanu un šifrēšanu.

---

## Failu lomas

## `src/Controller/FinancialController.php`

Kontrolieris, kas:

- definē API maršrutus (`/api/harmony/...`);
- saņem un apstrādā `Request`;
- izsauc servisa metodes;
- veido vienotu JSON atbildes formātu:
  - `successResponse(...)`
  - `errorResponse(...)`

Galvenie endpointu tipi:

- konta izveide un iegūšana;
- transakciju izveide un iegūšana;
- filtrēšana pēc diapazona (balance/amount);
- konta kopsavilkums un vēsture;
- šifrēšanas statusa debug endpoints.

---

## `src/Service/FinancialService.php`

Biznesa loģikas/slāņa fails, kas:

- veido jaunus `Account` un `Transaction` ierakstus;
- saglabā tos MongoDB (`persist` + `flush`);
- veic meklējumus:
  - pēc konta numura;
  - pēc SSN;
  - pēc summu diapazona;
  - visi konti/transakcijas.

Šis fails izolē datu piekļuvi no kontroliera (good practice).

---

## `src/Document/Account.php`

MongoDB dokuments (`accounts` kolekcija), kas apraksta konta datus:

- `id`
- `customerName`
- `accountNumber` *(šifrēts, equality query)*
- `balance` *(šifrēts, range query)*
- `ssn` *(šifrēts, equality query)*
- `email`
- `createdAt`

Satur getter/setter metodes un `createdAt` inicializāciju konstruktorā.

---

## `src/Document/Transaction.php`

MongoDB dokuments (`transactions` kolekcija), kas apraksta transakciju datus:

- `id`
- `accountNumber` *(šifrēts, equality query)*
- `amount` *(šifrēts, range query)*
- `transactionType`
- `description`
- `cardNumber` *(šifrēts)*
- `cvv` *(šifrēts)*
- `expiryDate` *(šifrēts)*
- `merchantName`
- `transactionDate`
- `status`

Konstruktorā:
- `transactionDate` tiek iestatīts uz current datetime;
- `status` pēc noklusējuma ir `pending`.

---

## `config/packages/doctrine_mongodb.yaml`

Doctrine MongoDB konfigurācija:

- MongoDB serveris no `MONGODB_URI`;
- datubāze no `MONGODB_DB`;
- dokumentu mapēšana no `src/Document`;
- auto-encryption konfigurācija:
  - crypt shared library ceļš;
  - lokālais KMS atslēgas materiāls;
- `when@prod` sadaļa optimizē veiktspēju (proxy/hydrator caching).

---

## Šifrēšana (kāpēc svarīgi)

Projektā tiek izmantota MongoDB Queryable Encryption ideja:

- sensitīvie lauki netiek glabāti plaintext;
- daļai lauku iespējami equality/range vaicājumi arī šifrētā veidā;
- konfigurācija + anotācijas uz dokumentu laukiem strādā kopā.

---

## Ātrs “ko skatīties, ja jāizprot kods”

1. Sāc ar `FinancialController` (redzēsi API virsmu).
2. Tad ej uz `FinancialService` (sapratīsi datu operācijas).
3. Tad skaties `Account` un `Transaction` (datu modelis + šifrēšana).
4. Beigās `doctrine_mongodb.yaml` (savienojums un ODM/encryption iestatījumi).

---

## Piezīme nākotnei

Ja izmanto šo projektu kā piemēru, fokusējies uz:

- skaidru atdalījumu: Controller vs Service vs Document;
- konsekventu JSON atbilžu struktūru;
- sensitīvo datu modelēšanu ar šifrēšanas anotācijām;
- konfigurācijas centralizēšanu `doctrine_mongodb.yaml`.
