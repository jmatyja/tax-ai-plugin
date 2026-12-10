# Cytowanie: konwencje i sprawdzanie

Stan na 2026-11-29. Powołanie bierz z pola `citeAs` wyniku narzędzia albo z `cite`; poniższe konwencje służą
do tego, żeby tekst, który piszesz, dało się potem sprawdzić jednym `verify_document_citations`.

## Jak zapisać powołanie

| Źródło | Postać | Przykład |
|---|---|---|
| Przepis | artykuł i jednostki w kolejności art. → ust. (albo §) → pkt → lit., potem ustawa | art. 86 ust. 1 ustawy o VAT; art. 70 § 1 Ordynacji podatkowej |
| Wyrok, postanowienie, uchwała | rodzaj, sąd, data, sygnatura | wyrok NSA z dnia 5 czerwca 2024 r., sygn. akt I FSK 100/23 |
| Interpretacja | rodzaj, organ, data, sygnatura | interpretacja indywidualna Dyrektora KIS z dnia 12 marca 2025 r., sygn. 0114-KDIP1-1.4012.1.2025.1.AB |

- Przy pierwszym powołaniu przepisu podaj pełną nazwę ustawy, potem skrót (ustawa o VAT, ustawa o CIT,
  ustawa o PIT, Ordynacja podatkowa). Przepis bez ustawy obok jest niesprawdzalny: narzędzie odda go
  z `checked: false`.
- Organ, sąd, datę i sygnaturę przepisuj z wyniku narzędzia, nie z pamięci.
- Identyfikatorów technicznych (`eliId`) nie pokazuj użytkownikowi.

## Jak zapisać cytat

- Cytat stoi w cudzysłowie polskim („…”) i jest dosłowny. Opuszczenie wewnątrz cytatu oznacz „(…)”
  i potraktuj części po obu stronach jako osobne cytaty do sprawdzenia.
- Źródło stoi w tym samym zdaniu co cytat: przed nim („Zgodnie z art. 86 ust. 1 ustawy o VAT „…””) albo
  po nim w nawiasie („…” (wyrok NSA z dnia …, sygn. akt …)). `verify_document_citations` przypisuje cytat
  do najbliższego powołania, najpierw z tego samego zdania; cytat bez powołania w pobliżu wraca jako
  niesprawdzony.
- Cytuj tylko teksty z `citable: true`: tezę, pełny tekst orzeczenia albo interpretacji, brzmienie przepisu,
  tekst z ustawy zmieniającej. Streszczenie, stanowisko organu i argumenty opisane przez model
  (`citable: false`) relacjonuj własnymi słowami.
- Cytat krótszy niż 20 znaków niczego nie dowodzi i nie jest sprawdzany: przytocz dłuższy fragment albo
  zrezygnuj z cudzysłowu.

## Rozmowa a pismo

- W odpowiedzi w rozmowie wklej `markdown` z `cite`: cytat, powołanie i link do źródła.
- W piśmie, mailu i notatce użyj `plain`: adresów stron w piśmie się nie umieszcza.
- Stan źródła (interpretacja nieaktualna, przepis uchylony, orzeczenie rozpoznane potem przez NSA, dalszy tok
  nieznany) napisz przy powołaniu także w piśmie.

## Kolejność przy pisaniu pisma

1. Zbierz źródła: `get_provision`, `get_judgment`, `get_tax_interpretation`.
2. Każdy cytat, który ma się znaleźć w piśmie: `cite`, do tekstu trafia `plain`.
3. Gotowy tekst: `verify_document_citations`. Popraw wszystko z `exists: false` i `verified: false`,
   a pozycje z `checked: false` nazwij użytkownikowi jako niesprawdzone.
