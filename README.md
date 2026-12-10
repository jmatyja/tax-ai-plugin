# Tax AI – polskie podatki w Claude

Produkt Legal AI sp. z o.o. Serwer: `https://tax-ai.pl/mcp`.

Plugin łączy Claude z polskimi źródłami podatkowymi dla biur rachunkowych, doradców podatkowych i księgowych:

- interpretacje podatkowe (indywidualne, ogólne, objaśnienia MF) i wyroki NSA oraz WSA w sprawach podatkowych;
- 30 ustaw podatkowych z brzmieniem na wskazany dzień i historią zmian;
- biała lista VAT (z dowodem sprawdzenia `requestId` MF) i VIES;
- kursy NBP według reguły podatkowej, odsetki za zwłokę, stawki, limity i terminy, liczone przez serwer.

Każdy wynik ma identyfikator źródła, datę stanu i podstawę prawną; cytaty i sygnatury są sprawdzane w bazie. To narzędzie do pracy na źródłach, nie doradztwo podatkowe.

## Instalacja

1. Załóż konto: https://tax-ai.pl/rejestracja (14 dni za darmo).
2. Dodaj plugin w Claude albo własny konektor z adresem `https://tax-ai.pl/mcp`.
3. Zaloguj się kontem z kroku 1 i zezwól na dostęp.

Skill `skills/podatki/SKILL.md` mówi Claude, kiedy sięgać po plugin, w jakiej kolejności wywoływać narzędzia i jak cytować.

## Dane

Plugin nie uruchamia niczego na komputerze użytkownika. Wywołania narzędzi (argumenty takie jak pytanie, numer artykułu, sygnatura, NIP, rachunek, kwoty i daty) trafiają wyłącznie do serwera `https://tax-ai.pl/mcp` po zalogowaniu kontem Tax AI (OAuth). Serwer sprawdza NIP i rachunki w publicznych rejestrach (wykaz podatników VAT MF, VIES Komisji Europejskiej) i niczego nie zapisuje ani nie wysyła w imieniu użytkownika. Telemetria nie zawiera wartości argumentów ani treści wyników. Szczegóły: https://tax-ai.pl/polityka-prywatnosci

## Licencja

Manifest i instrukcje skilla: MIT (plik `LICENSE`). Usługa Tax AI, jej baza i znaki towarowe nie są objęte licencją; korzystanie z konektora wymaga konta i podlega regulaminowi https://tax-ai.pl/regulamin.

Pomoc: https://tax-ai.pl/pomoc · Regulamin: /regulamin · Prywatność: /polityka-prywatnosci
