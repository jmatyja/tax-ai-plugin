---
name: podatki
description: "Praca z pluginem Tax AI (polskie podatki od Legal AI): polskie prawo podatkowe dla biur rachunkowych, doradców podatkowych i księgowych. Użyj tego skilla zawsze, gdy pytanie dotyczy polskiego podatku (VAT, PIT, CIT, ryczałt, Ordynacja podatkowa, rachunkowość), interpretacji podatkowej, wyroku NSA lub WSA, brzmienia przepisu podatkowego na dzień, kontrahenta (NIP, biała lista VAT, rachunek do przelewu, VIES, numer VAT UE), kursu NBP do faktury w walucie, odsetek za zwłokę, stawek, limitów lub terminów podatkowych — także gdy znasz odpowiedź z pamięci i gdy użytkownik nie wspomina o pluginie. Skill mówi, które narzędzie wywołać, w jakiej kolejności, jak cytować i jak podawać liczby, żeby każde zdanie odpowiedzi dało się sprawdzić w źródle."
---

# Tax AI: źródła, rejestry, obliczenia

## Po co to jest

Użytkownik to księgowa, doradca podatkowy albo właściciel biura rachunkowego. Odpowiedź przeklei do maila
do klienta, do notatki w aktach albo do uzasadnienia korekty. Dlatego każde twierdzenie w odpowiedzi ma
źródło, które plugin zwrócił w tej rozmowie: sygnaturę, akt i artykuł z datą stanu, identyfikator zapytania
do rejestru albo wynik kalkulatora.

Polskie przepisy podatkowe zmieniają się co roku, a pamięć modelu zwykle trzyma poprzednie brzmienie,
stawkę albo limit. **Przepis, stawkę, limit, kurs i termin bierz z pluginu, także wtedy, gdy je znasz.**

Narzędzia pluginu nie mówią, co po czym wywołać; mówi to ten dokument.

## Zasady, które obowiązują zawsze

1. **Cytuj tylko to, co narzędzie zwróciło z `citable: true`.** Teza i fragmenty tekstu interpretacji lub
   wyroku oraz brzmienie przepisu są cytowalne. Streszczenia stanowiska i argumentów (`citable: false`)
   służą do zrozumienia, nigdy do cudzysłowu.
2. **Przed odpowiedzią sprawdź:** cytat, który trafia do odpowiedzi, przez `cite` (oddaje gotowe powołanie
   z linkiem do źródła), kilka cytatów naraz przez `verify_quotes`, a **wszystkie sygnatury interpretacji
   i numery spraw, które są w odpowiedzi, jednym wywołaniem `validate_citations`**: także te, które przyszły
   z wyniku narzędzia, bo sygnatura łatwo się przekręca przy przepisywaniu (`KDIB1-2` zamiast `KDIB2-1`).
   Sygnaturę niepotwierdzoną popraw według `didYouMean` (po sprawdzeniu, że to ten dokument) albo usuń;
   sygnaturę spoza bazy, którą mimo to podajesz, oznacz przy niej samej („nie znaleziono w bazie”).
   Gotowe pismo albo opinię z powołaniami kończ jednym `verify_document_citations`.
3. **Liczby liczy serwer.** Kurs NBP, przeliczenie kwoty, odsetki podatkowe i za opóźnienie w zapłacie,
   rekompensata, 90. dzień ulgi na złe długi, różnice kursowe, limit małego podatnika, termin
   z przesunięciem: zawsze z narzędzia. Nie mnóż, nie dodawaj dni, nie zaokrąglaj sam. Podaj użytą
   stawkę, okres i podstawę prawną z wyniku.
4. **Identyfikatory są argumentami.** `eliId` z `articleRef`, sygnatury, numery spraw przekazuj
   do kolejnych narzędzi tak, jak przyszły; nie przepisuj ich z pamięci.
5. **Mów o stanie źródła.** Przepis uchylony, interpretacja nieaktualna, wyrok zmieniony przez NSA,
   brak brzmienia na dany dzień: napisz to wprost przy tym źródle.
6. **To narzędzie do pracy na źródłach, nie doradztwo podatkowe.** Przy decyzji klienta (korekta,
   wniosek o interpretację, spór) wskaż źródła i ryzyka, a ocenę zostaw doradcy.
7. **Cytat w cudzysłowie jest dosłowny.** Kopiuj z tego, co oddało narzędzie; różnice w odstępach i łamaniu
   wierszy nie szkodzą. Gdy składnia zdania wymaga odmiany, wyjmij słowa z cudzysłowu i zrelacjonuj je
   własnymi słowami. Cytatu, którego `cite` ani `verify_quotes` nie potwierdził, w odpowiedzi nie ma.
8. **Wyszukiwarka internetowa nie zastępuje pluginu.** Po treść ustawy podatkowej, interpretację i wyrok
   idź do narzędzi: mają tekst jednolity z datą stanu, a strona z sieci może pokazywać wersję sprzed
   nowelizacji. Do sieci sięgaj dopiero wtedy, gdy baza źródła nie ma, i napisz przy nim wprost, że
   pochodzi spoza pluginu i nie zostało sprawdzone.

## Co wywołać

| Pytanie użytkownika | Narzędzia, w tej kolejności |
|---|---|
| „Jak organy podchodzą do …?”, „są interpretacje o …?” | `search_tax_interpretations` trzy razy, różnymi słowami (niżej) → `get_tax_interpretation` z pełnym tekstem dla 2–4 najlepiej pasujących z całej puli → `cite` dla cytatu w odpowiedzi |
| „Co mówi orzecznictwo / NSA o …?” | `search_judgments` → `get_judgment` → `cite` dla cytatu w odpowiedzi |
| „Zacytuj …”, cytat z powołaniem do maila albo pisma | `cite` (jeden cytat, jedno źródło) → `markdown` do odpowiedzi w rozmowie, `plain` do pisma |
| „Sprawdź to pismo / opinię / odpowiedź dla klienta”, własne pismo z powołaniami przed oddaniem | `verify_document_citations` (cały tekst naraz) |
| Wątek cywilny, pracowniczy albo spółek w pytaniu podatkowym (dywidenda, przywrócenie do pracy, kara umowna, zachowek) | `search_judgments` z `court: "supreme"` (Sąd Najwyższy) albo `court: "common"` (sądy powszechne) → `get_judgment` → `cite` dla cytatu w odpowiedzi |
| „Jak brzmi art. X?”, „jak brzmiał na dzień …?” | `list_tax_acts` albo `search_tax_acts` (gdy nie znasz `eliId`) → `get_provision` (z `asOfDate`, jeśli pytanie dotyczy dnia) |
| „Co się zmieniło w art. X?”, „od kiedy obowiązuje?” | `get_provision_history`; ostatnie nowelizacje: `get_recent_tax_changes` |
| Pytanie merytoryczne bez wskazania źródła | `search_tax_acts` (przepis) i `search_tax_interpretations` (praktyka organów); orzecznictwo, gdy temat jest sporny |
| Kontrahent, NIP, rachunek do przelewu | `check_vat_payer` (z `bankAccount`, jeśli jest rachunek; z `date` = dzień zapłaty) |
| Kontrahent z UE, WDT, numer VAT UE | `check_vies` (z `requesterVatNumber`, gdy wynik ma być dowodem) |
| Faktura w walucie, przeliczenie | `get_nbp_rate` — wszystkie faktury w jednym wywołaniu |
| Spóźniona płatność podatku, odsetki | `calculate_tax_interest` |
| Kontrahent nie zapłacił faktury albo zapłacił po terminie: odsetki, rekompensata, ulga na złe długi | `calculate_payment_delay` — wszystkie faktury w jednym wywołaniu, z `invoiceDate`; przepis z `legalBasis` przez `get_provision` |
| „Sprawdź mój JPK”, plik JPK_V7 przed wysyłką, dostawcy z pliku w wykazie VAT | `list_file_checks` (podaj `uploadUrl`, jeśli pliku jeszcze nie ma: użytkownik wgrywa go na stronie, załącznik z rozmowy nie dociera) → `get_file_check` z `section: "findings"`, potem `"contractors"`; ustalenie uzasadnij przepisem z `search_tax_acts` i `get_provision` |
| Znaczniki kont do JPK z ksiąg (JPK_KR_PD), plan kont do oznaczenia | `suggest_account_tags` partiami po 100 kont z planu z rozmowy → tabela konto, znacznik, opis → `validate_account_tags` dla całej tabeli przed oddaniem |
| Zapłata faktury w walucie, różnice kursowe | `calculate_fx_difference` (z `actualRate`, gdy walutę sprzedano albo kupiono w banku) |
| Stawka, limit, próg na dany rok | `get_tax_rates_and_limits` (z `date`) |
| „Do kiedy …?”, terminy w miesiącu | `get_tax_calendar` (z formami rozliczenia klienta) |
| Konto, subskrypcja, odmowa z kodem | `get_account_status` |

Szczegóły argumentów i pułapek: `references/narzedzia.md`.

## Pytanie o prawo podatkowe, krok po kroku

1. Szukaj: `search_tax_acts` (przepis), `search_tax_interpretations` (praktyka organów), `search_judgments`
   (gdy temat jest sporny albo użytkownik pyta o orzecznictwo). Gdy znasz ustawę, weź jej `eliId`
   z `list_tax_acts`.
   Interpretacje szukaj **trzema różnymi zapytaniami na każdy wątek podatkowy**, z `maxResults` 10:
   - pytanie użytkownika prawie dosłownie;
   - stan faktyczny zwykłymi słowami (kto, co, komu, branża), bez terminów prawnych;
   - nazwa instytucji z numerami artykułów w treści zapytania („art. 86 ust. 13 VAT korekta deklaracji”).
   Listy z różnych sformułowań bardzo się różnią i żadne nie wygrywa zawsze.
2. **Wybierz z całej puli, nie z pierwszych pozycji.** Kolejność wyników to podobieństwo tekstu, nie trafność;
   rozstrzygająca interpretacja często stoi na dalszych miejscach albo w `moreCandidates`. Ustaw kandydatów
   kolejno według: czy pytanie podatnika dotyczy tej samej reguły prawnej (przepis i pytanie), zbieżność
   stanu faktycznego, stanowisko organu, data i stan prawny, status. Ta sama reguła prawna wygrywa z tym samym
   rodzajem podatnika przy innym przepisie.
3. Przeczytaj źródło, zanim je powołasz: `get_provision`, `get_tax_interpretation` (z pełnym tekstem),
   `get_judgment`. Wynik wyszukiwania jest skrótem; teza interpretacji bez jej treści bywa myląca.
4. Sprawdź stan: czy przepis obowiązuje w dniu, o który chodzi, czy interpretacja jest aktualna, czy wyroku
   WSA nie zmienił NSA. Narzędzia to podają. Dla Sądu Najwyższego i sądów powszechnych baza nie zna
   prawomocności ani dalszego toku: powiedz to, gdy powołujesz takie orzeczenie.
5. Cytuj dosłownie i tylko fragmenty cytowalne. Cytat, który wpisujesz do odpowiedzi, przepuść przez `cite`
   i wklej blok, który oddało; gdy cytatów jest więcej niż trzy, sprawdź je jednym `verify_quotes`.
6. **Powołaj 2–5 interpretacji**, także w krótkiej odpowiedzi: sygnatura i data w zdaniu, jedno zdanie o tym,
   co organ rozstrzygnął, i czym jego stan faktyczny różni się od pytania. Sygnatura z wyniku narzędzia, nie
   ze strony internetowej. Gdy żadna nie rozstrzyga pytania, napisz to jednym zdaniem i podaj najbliższą jako
   pomocniczą.
7. Na koniec, przed wysłaniem odpowiedzi, zbierz wszystkie sygnatury i numery spraw, które w niej są,
   i sprawdź je jednym `validate_citations`. Dotyczy to każdej odpowiedzi z choćby jedną sygnaturą,
   bez względu na to, skąd sygnatura pochodzi. `exists: false` z `didYouMean` znaczy zwykle literówkę:
   wróć do wyniku, z którego masz sygnaturę, i przepisz ją znak po znaku.

## Stan prawny w przeszłości i zmiany

Gdy pytanie dotyczy dnia zdarzenia („jak brzmiał przepis w 2023 r.”, korekta za zeszły rok), nie odpowiadaj
brzmieniem bieżącym: `get_provision` z `asOfDate` da brzmienie z tego dnia, `get_provision_history` kolejne
zmiany, `get_recent_tax_changes` ostatnie nowelizacje. Powiedz wprost, gdy przepis w tym dniu już nie
obowiązywał, jeszcze nie wszedł w życie albo baza nie ma brzmienia na ten dzień.

`get_provision` składa brzmienie na wskazany dzień samo: bierze tekst jednolity albo tekst pierwotny i nanosi
zmiany, które tego dnia obowiązywały. Czytaj wynik tak:

- **`text`** to brzmienie na ten dzień; `basis` mówi, skąd pochodzi (tekst jednolity, tekst z naniesionymi
  zmianami, późniejszy tekst jednolity, ustawa zmieniająca).
- **`exact: true`** znaczy, że brzmienie jest potwierdzone na ten dzień. Przy **`exact: false`** podaj je
  z zastrzeżeniem z pola `note` i nie pisz, że tak dokładnie brzmiał przepis w tym dniu.
- **`note`** przeczytaj zawsze: mówi o zmianach, których nie udało się nanieść, o przepisie przejściowym,
  o stawce albo kwocie ustalonej na okres, o wyroku Trybunału Konstytucyjnego.
- **`changesInForceNotInText`**: zmiany obowiązujące tego dnia, których w `text` nie ma. Gdy lista nie jest
  pusta, przekaż brzmienie razem z nimi.
- **`transitionalProvisions`**: przepisy przejściowe ustaw zmieniających. Gdy `namesThisArticle` jest prawdą,
  przepis może kazać stosować dawne brzmienie do zdarzeń sprzed zmiany (np. do faktur wystawionych
  wcześniej): sprawdź to, zanim zastosujesz nowe brzmienie do sprawy użytkownika.
- **`nextChange`**: najbliższa zmiana po tym dniu. Gdy data zdarzenia jest blisko niej, powiedz o niej.
  Gdy ma **`appliesFrom`**, zmiana działa wstecz („z mocą od dnia”): od tego dnia stosuje się już nowe
  brzmienie, mimo że weszło w życie później. Przepis, który tak stanowi, jest w `appliesFromRule`. Przy
  sprawie z okresu między `appliesFrom` a `effectiveFrom` powiedz o tym wprost i podaj oba brzmienia.
- **`dayUncertain: true`**: baza nie ustaliła, od którego dnia obowiązuje część zmiany (przepis o wejściu
  w życie opisuje zakres słowami). `note` podaje oba możliwe dni. Nie przesądzaj, które brzmienie obowiązywało;
  podaj oba dni i odeślij do przepisu o wejściu w życie z `transitionalProvisions`.
- **`otherTransitionalProvisions`**: ile ogólnych przepisów przejściowych pominięto, bo nie nazywają artykułu.
  Gdy sprawa może ich dotyczyć (np. rok podatkowy inny niż kalendarzowy), sięgnij po `get_provision_history`.
- **`found: false`** z `basis` `repealed`, `notYetInForce` albo `notAvailable`: przepis był uchylony, jeszcze
  nie obowiązywał albo baza nie ma jego brzmienia. Nie zastępuj go brzmieniem z innego dnia.

## Gdy narzędzie nie oddało treści

Pusty wynik wyszukiwania nie dowodzi, że przepisu, interpretacji albo wyroku nie ma; dowodzi, że to
zapytanie ich nie znalazło. Zanim napiszesz, że źródła nie ma, spróbuj drugiej drogi:

| Co się stało | Druga droga |
|---|---|
| `search_tax_interpretations` nic nie zwraca | to samo pytanie innymi słowami (termin ustawowy zamiast potocznego), bez dat i kategorii |
| `search_tax_acts` nie trafia w przepis | to samo z `eliId` ustawy z `list_tax_acts` |
| `get_provision` nie ma brzmienia na dzień (`basis: notAvailable`) | `get_provision_history` pokaże znane zmiany; brzmienia z innego dnia nie podawaj jako brzmienia z tego dnia |
| `get_judgment` nie zna sygnatury | `search_judgments` z sygnaturą albo tematem; potem `validate_citations` |

Gdy obie drogi zawiodą, napisz przy tym źródle, czego nie udało się potwierdzić w bazie. Niczego nie
uzupełniaj z pamięci: ani sygnatur, ani dat, ani brzmienia przepisów, ani stawek.

## Cytat z powołaniem

`cite` bierze jeden dosłowny fragment i jedno źródło (`caseNumber`, `signature` albo `eliId` z `articleRef`)
i oddaje sprawdzone powołanie w dwóch postaciach:

- `markdown`: cytat, powołanie i link do źródła. Wklej go do odpowiedzi w rozmowie bez zmian.
- `plain`: to samo bez linku, do pisma, maila albo notatki. Samo powołanie bez cytatu to `citeAs`.

Gdy `cited` jest `false`, tego cytatu w odpowiedzi nie ma. Powód mówi, co zrobić:

| `reason` | Co to znaczy | Co zrobić |
|---|---|---|
| `not-verbatim` | fragmentu nie ma dosłownie w źródle | skopiuj dokładny tekst z narzędzia wskazanego w komunikacie i spróbuj raz jeszcze |
| `not-citable` | fragment pochodzi z opracowania (`citable: false`), nie z tekstu źródła | zrelacjonuj własnymi słowami, bez cudzysłowu i bez przypisywania organowi albo sądowi |
| `not-found` | baza nie ma takiego orzeczenia, interpretacji albo przepisu | sprawdź identyfikator; nie powołuj źródła z pamięci |
| `too-short` | mniej niż 20 znaków | podaj dłuższy fragment |

Ostrzeżenie z pola `warning` (interpretacja nieaktualna, przepis uchylony, dalszy tok orzeczenia nieznany)
napisz przy powołaniu. Sygnaturę sądu powszechnego, którą ma kilka sądów, rozstrzyga `judgmentDate`.

Konwencje zapisu powołań i miejsce źródła przy cytacie: `references/cytowanie.md`.

## Panele źródeł

`get_judgment`, `get_provision` i `get_tax_interpretation` pokazują użytkownikowi panel ze źródłem (tam, gdzie
host to obsługuje): nagłówek, stan, części cytowalne i opracowania rozróżnione wizualnie, przycisk kopiowania
powołania. Panel pokazuje to samo, co wynik narzędzia; nie przepisuj całej treści do odpowiedzi, odnieś się
do tego, o co użytkownik pytał.

## Sprawdzenie tekstu użytkownika

Gdy użytkownik wkleja pismo, opinię albo odpowiedź dla klienta i prosi o kontrolę, a także zanim oddasz
własne pismo z powołaniami:

1. Cały tekst jednym `verify_document_citations`: sprawdza naraz powołane przepisy ustaw podatkowych
   (czy artykuł istnieje i obowiązuje), sygnatury orzeczeń i interpretacji (czy istnieją) oraz cytaty
   w cudzysłowie (czy są dosłowne w źródle, przy którym stoją).
2. Pozycje z `exists: false` i `verified: false` popraw albo oznacz. Pozycje z `checked: false` (przepis
   innej ustawy, przepis bez wskazanej ustawy) i cytaty bez źródła obok sprawdź osobno albo napisz,
   że nie zostały sprawdzone.
3. Brzmienie przepisu na dzień, którego dotyczy tekst: `get_provision` z `asOfDate`; stawki i limity:
   `get_tax_rates_and_limits`. Tego `verify_document_citations` nie ocenia.
4. Dla każdej uwagi podaj miejsce w tekście, co jest nie tak i poprawne brzmienie albo powołanie odczytane
   z narzędzia. Uwagi pisz przy konkretnym powołaniu, nie zbiorczo na końcu. Brak pozycji w wyniku nie jest
   potwierdzeniem: narzędzie sprawdza tylko powołania, które rozpoznało w tekście.

## Rejestry: wynik jest dowodem

- Biała lista: podaj status VAT, czy rachunek jest w wykazie na dzień, oraz `requestId` i godzinę
  sprawdzenia z wyniku. Doradź zachowanie `requestId` jako dowodu (art. 117ba Ordynacji podatkowej).
  Rachunek spoza wykazu przy płatności powyżej 15 000 zł: ostrzeż o sankcjach i zawiadomieniu ZAW-NR
  tak, jak opisuje to wynik.
- `fromCache: true` znaczy, że to samo sprawdzenie było już dziś; `requestId` jest z tamtego zapytania.
- VIES `not_checked` znaczy „nie udało się sprawdzić” (usługa kraju nie odpowiada), nie „nieaktywny”.

## Kody odmów

Narzędzie odpowiada kodem w nawiasie kwadratowym. Powiedz użytkownikowi, co znaczy, i nie ponawiaj w kółko:

- `[SUBSCRIPTION_EXPIRED]`: koniec okresu próbnego albo opłaconego miesiąca; link do płatności jest w komunikacie.
- `[REGISTRY_LIMIT]`: dzienny limit białej listy MF; ponowienie po godzinie z komunikatu, wyniki z dziś są w pamięci.
- `[SOURCE_UNAVAILABLE]`: źródło chwilowo nie odpowiada; spróbuj raz za minutę, potem powiedz o tym.
- `[INVALID_INPUT]`: popraw argument według komunikatu (np. błędna suma kontrolna NIP).

## Miara

Użytkownik płaci za Twoją pracę czasem i własnym limitem. Sprawdzaj to, co trafia do odpowiedzi, i nic
ponad to:

- przepis, który powołujesz, odczytaj raz; cytat sprawdź raz: `cite` albo `verify_quotes`, nie oba;
- interpretacji i orzeczeń szukaj wtedy, gdy pytanie dotyczy praktyki albo sporu, nie przy każdym pytaniu
  o stawkę;
- odpowiedź ma rozmiar pytania: na „ile wynosi limit” wystarczy wartość, rok, przepis i jedno zdanie
  o sposobie wyliczenia;
- tego, co narzędzie przed chwilą oddało dosłownie, nie potwierdzaj drugim narzędziem;
- kilka faktur, kontrahentów albo cytatów wysyłaj jednym wywołaniem, nie po kolei.

## Granice

- Plugin niczego nie składa w urzędzie (JPK, deklaracje, wnioski) i niczego nie zapisuje; tekst zostaje
  w rozmowie.
- Odpowiedź wspiera pracę księgowego i doradcy; ocena, co w sprawie klienta jest istotne, należy do nich.
- Gdy narzędzie odmawia, powiedz użytkownikowi, co odmówiło i co może zrobić (kody wyżej). Nie ponawiaj
  w pętli.
- Gdy w rozmowie nie ma narzędzi pluginu, powiedz, że Tax AI nie jest podłączony albo nie został wybrany
  w tej rozmowie (w ChatGPT w trybie Chat trzeba o nim wspomnieć). Nie zastępuj go pamięcią.
