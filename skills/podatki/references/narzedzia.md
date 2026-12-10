# Narzędzia pluginu: argumenty i pułapki

Stan na 2026-11-30 (27 narzędzi). Nazwy i opisy są zamrożone (ADR-0015, ADR-0021, ADR-0022, ADR-0023, ADR-0024).

## Źródła prawa

| Narzędzie | Argumenty | Uwagi |
|---|---|---|
| `search_tax_interpretations` | `query` (słowami użytkownika), opcjonalnie `category` („Interpretacja indywidualna”, „Interpretacja ogólna”, „Objaśnienia podatkowe”), `dateFrom`, `dateTo`, `maxResults` | wynik: sygnatura, data, status, teza (`citable`); po pełny dokument `get_tax_interpretation`; ponad `maxResults` do 20 kandydatów w `moreCandidates` (sygnatura, data, teza, pytanie podatnika) z `selectionHint` |
| `get_tax_interpretation` | `signature` dokładnie z wyniku, `includeFullText` | części oznaczone `citable`; stanowisko i argumenty bywają streszczeniem (niecytowalne); pokazuje panel interpretacji |
| `find_related_tax_interpretations` | `signature` | interpretacje w podobnej sprawie |
| `search_judgments` | `query` albo sygnatura, `court` (`administrative` domyślnie, `supreme`, `common`), `taxOnly` (domyślnie tak, tylko sądy administracyjne), daty | NSA i WSA domyślnie; Sąd Najwyższy i sądy powszechne po wskazaniu `court`; dalsze losy wyroku znane tylko dla sądów administracyjnych |
| `get_judgment` | `caseNumber`, `includeFullText` | orzeczenie dowolnego z tych sądów: teza, rozstrzygnięcie, przepisy; pokazuje panel orzeczenia |
| `list_tax_acts` | — | 31 ustaw z `eliId` (np. VAT `DU/2004/535`, CIT `DU/1992/86`, PIT `DU/1991/350`, Ordynacja `DU/1997/926`, ryczałt `DU/1998/930`, opóźnienia w transakcjach handlowych `DU/2013/403`) |
| `search_tax_acts` | `query`, opcjonalnie `eliId` | zwraca `eliId` i `articleRef` do `get_provision` |
| `get_provision` | `eliId`, `articleRef` (np. „art. 86 ust. 1”), opcjonalnie `asOfDate` | brzmienie na dzień złożone z tekstu i zmian (`basis`, `exact`, `note`), zmiany nienaniesione (`changesInForceNotInText`), oczekujące (`pendingChanges`, `nextChange`), przepisy przejściowe (`transitionalProvisions`); przy `found: false` powód w `basis`; dla aktów bez historii w bazie tekst jednolity z listą zmian; pokazuje panel przepisu |
| `get_provision_history` | `eliId`, `articleRef` | wersje z datami i ustawami zmieniającymi; `appliesFrom` przy zmianie z mocą wsteczną |
| `get_recent_tax_changes` | `days`, `limit` | nowelizacje z datami wejścia w życie |
| `verify_quotes` | lista `{quote, signature | caseNumber | eliId+articleRef}` | do 25; cytat musi występować dosłownie |
| `validate_citations` | lista sygnatur i numerów spraw: wszystkie z odpowiedzi, w jednym wywołaniu | do 50; przy `exists: false` pole `didYouMean` podaje istniejące sygnatury interpretacji o tym samym numerze sprawy (przekręcony symbol komórki) |
| `cite` | `quote` oraz dokładnie jedno źródło: `caseNumber` (opcjonalnie `judgmentDate`), `eliId` z `articleRef` albo `signature` | cytat dosłowny: `markdown` (z linkiem), `plain`, `citeAs`, `sourceUrl`, `warning`; inaczej `cited: false` z powodem (`not-verbatim`, `not-citable`, `not-found`, `too-short`) |
| `verify_document_citations` | `text` (do 200 000 znaków) | przepisy ustaw podatkowych (do 40), sygnatury orzeczeń i interpretacji (po 25), cytaty (do 20); przepis innej ustawy albo bez wskazanej ustawy: `checked: false` |

Wyniki źródeł niosą `sourceUrl`: link do strony źródła (orzeczenia sądów powszechnych go nie mają). Podaj go
użytkownikowi przy powołaniu, gdy odpowiedź trafia do rozmowy; w piśmie linków nie umieszczaj.

## Rejestry

| Narzędzie | Argumenty | Uwagi |
|---|---|---|
| `check_vat_payer` | `items`: do 30 pozycji `{nip | regon | bankAccount, bankAccount?}`, `date` (dzień zapłaty), `fresh` | jedna lista = jedno zapytanie do MF; błędna pozycja nie psuje reszty; `requestId` w `evidence`; dzienny limit MF |
| `check_vies` | `vatNumbers` (z kodem kraju, do 10), `requesterVatNumber` | numer konsultacji tylko z numerem pytającego; `not_checked` ≠ nieaktywny |

## Liczby

| Narzędzie | Argumenty | Uwagi |
|---|---|---|
| `get_nbp_rate` | `items`: do 50 `{currency, date, amount?}` | kurs z ostatniego dnia roboczego **przed** datą (tabela z tego samego dnia nie jest brana); kwota w zł zaokrąglona do grosza |
| `get_tax_rates_and_limits` | `date`, `category` (VAT, PIT, CIT, Ordynacja, Płatności) | tabela z okresami i przepisem oraz wartości wyliczane z NBP (limit małego podatnika, limit 9% CIT, stawki odsetek); kategoria Płatności: punkty odsetek za opóźnienie, kwoty i progi rekompensaty |
| `calculate_tax_interest` | `amount`, `dueDate`, `paymentDate`, `rateKind` (`standard`, `reduced` — korekta w 6 miesięcy i zapłata w 7 dni, `increased` — art. 56b) | tylko zaległości podatkowe: okresy stawek, zaokrąglenie do złotych, próg 8,70 zł; terminy od 2016 r. |
| `calculate_payment_delay` | `items`: do 50 faktur w złotych `{amount (brutto), dueDate, paymentDate?, invoiceDate?, reference?}`, `interestKind` (`commercial` domyślnie, `commercial_public_healthcare`, `civil`), `asOfDate` | niezapłacona faktura między firmami: odsetki z okresami stóp (stopa półroczna), rekompensata 40/70/100 euro w złotych z kursem, 90. dzień ulgi na złe długi, okres korekty VAT, rok zeznania i daty graniczne; bez `paymentDate` liczy do `asOfDate` (domyślnie dziś); bez `invoiceDate` nie poda dat granicznych; terminy od 2020 r.; częściową zapłatę podaj jako osobną pozycję; pole `notChecked` wymienia warunki, których serwer nie sprawdza |
| `calculate_fx_difference` | `items`: do 50 `{amount, currency, documentDate, settlementDate, kind (receivable albo payable), actualRate?, reference?}` | zrealizowane różnice kursowe metodą podatkową: kurs sprzed dnia przychodu albo kosztu i sprzed dnia zapłaty; `actualRate`, gdy walutę faktycznie sprzedano albo kupiono; `difference` dodatnie to przychód, ujemne to koszt; bez środków własnych na rachunku walutowym, kredytów i metody rachunkowej |
| `get_tax_calendar` | `year`, `month?`, `forms` (`vat_monthly`, `vat_quarterly`, `pit_monthly`, `pit_quarterly`, `lump_sum_monthly`, `lump_sum_quarterly`, `cit`, `pit_payer`) | termin ustawowy, termin po przesunięciu z soboty lub święta i przyczyna; bez ZUS i PIT-11 |

## Pliki (JPK_V7)

Załącznik z rozmowy nie dociera do pluginu. Plik JPK_V7M albo JPK_V7K użytkownik wgrywa sam, po zalogowaniu, na stronie
z pola `uploadUrl` (`/konto/pliki`); potem czytasz wynik narzędziami.

| Narzędzie | Argumenty | Uwagi |
|---|---|---|
| `list_file_checks` | — | sprawdzone pliki organizacji: `checkId`, okres, liczba błędów i ostrzeżeń, stan sprawdzania dostawców (`contractorCheck`), `uploadUrl`, miesięczny limit (`allowance`); ustalenia żyją 30 dni |
| `get_file_check` | `checkId`, `section` (`summary` domyślnie, `findings`, `contractors` — tylko wymagający uwagi, `contractors_all`), `offset`, `limit` (do 200) | `findings`: kod, waga (`error`, `warning`, `info`), sekcja, wiersz (`Lp`), numer dowodu, kontrahent, opis; `contractors`: `outcome` (`not_active`, `not_in_register`, `changed`, `failed`), status z wykazu, daty i `requestId` MF; kolejna strona przez `nextOffset` |

Reguły sprawdzają spójność pliku (sumy kontrolne, deklaracja z ewidencją, NIP, duplikaty, daty, stawki, oznaczenia KSeF),
a nie to, czy stawka albo odliczenie są właściwe dla transakcji. Przy `outcome: changed` sprawdź dostawcę przez
`check_vat_payer` z `date` równą dacie faktury. Stan `waiting_for_register` znaczy, że dzienny limit wykazu MF wstrzymał
sprawdzanie dostawców do godziny z `resumesAt`; reszta wyniku jest gotowa.

## Znaczniki kont (JPK_KR_PD)

Plan kont czytasz sam z załącznika w rozmowie i przekazujesz konta jako argumenty; serwer niczego nie zapisuje.

| Narzędzie | Argumenty | Uwagi |
|---|---|---|
| `suggest_account_tags` | `accounts`: do 100 `{id, name, parentName?}`, `entityType` (`other` domyślnie, `bank`, `insurance`, `public_benefit`, `investment_fund`, `brokerage`, `credit_union`), `maxCandidates` | dla każdego konta kandydaci z urzędowego słownika: `tag`, `description` (ścieżka w bilansie albo rachunku wyników), `score`; `taxTags`: 28 znaczników podatkowych do pola `S_12_3`; większy plan kont dziel na partie |
| `validate_account_tags` | `assignments`: do 300 `{id, tag, extraTag?, taxTag?}`, `entityType` | czy kody istnieją w słowniku dla tego rodzaju jednostki, ich opisy, `didYouMean` przy złej wielkości liter, konta bez znacznika, liczba kont z `INNE` |

Kandydaci wynikają ze zgodności słów nazwy konta z opisem znacznika: to propozycje. O znaczniku decyduje rola konta
w bilansie albo rachunku wyników (jednostki powiązane czy pozostałe, długo- czy krótkoterminowe, wartość, umorzenie czy
odpis), więc przy podobnych kandydatach dopytaj księgową. Kodu nie wymyślaj i nie poprawiaj z pamięci: gotową tabelę
przepuść przez `validate_account_tags`. Znacznika podatkowego nie dobieraj po nazwie konta.

## Konto

`get_account_status`: kto jest połączony, organizacja, subskrypcja, czy płatne narzędzia działają. Działa także po wygaśnięciu subskrypcji.

## Co wolno cytować

- **Z interpretacji i wyroku:** części oznaczone `citable: true` (teza, fragmenty pełnego tekstu). Streszczenia
  stanowiska, argumentów i stanu faktycznego napisał model na podstawie dokumentu: brzmią jak organ albo sąd,
  ale nimi nie są. Służą zrozumieniu, nie cytowaniu.
- **Z ustawy:** tekst przepisu z `get_provision`. Opis zmiany albo streszczenie nie jest przepisem.
- **Z rejestru:** status, daty i `requestId` dokładnie tak, jak przyszły.
- Pełny tekst (`includeFullText`) bierz dla jednego dokumentu naraz i wtedy, gdy potrzebujesz konkretnego
  fragmentu uzasadnienia; pełne teksty mają po kilkadziesiąt tysięcy znaków.

## Zapis powołań

Interpretacja: organ, data, sygnatura (np. „interpretacja indywidualna Dyrektora KIS z 12 marca 2025 r.,
0114-KDIP1-1.4012.1.2025.1.AB”). Wyrok: sąd, data, sygnatura (np. „wyrok NSA z 5 czerwca 2024 r., I FSK 100/23”).
Przepis: przy pierwszym powołaniu pełna nazwa ustawy, potem skrót; kolejność jednostek art. → ust. → pkt → lit.
Organ, datę i sygnaturę bierz z wyniku narzędzia. Identyfikatorów technicznych (`eliId`) nie pokazuj
użytkownikowi: podaj nazwę ustawy i artykuł.
