# Plan: Dział IV. Algorytmy i struktura programu (15 godz., `docs/dzial-4/`)

Tylko plan — stron, kart, paczek i pytań jeszcze nie ma. Źródła: `docs/dzial-1/wymagania-i-bhp.md` (blok „Dział IV”, wiersze 411–454), `docs/dzial-3/*`, `mkdocs.yml`, `AGENTS.md` (sekcje 4–5), `../inf-tt/AGENTS.md` (sekcja o konsoli Pythona).

Tematy (kolejność z `docs/index.md`, 3 godz. każdy):

| # | Temat | Plik | Efekty INF.03 (z tabeli wymagań) |
| :---: | --- | --- | --- |
| T1 | Etapy tworzenia programu komputerowego | `etapy-tworzenia-programu.md` | 5.1 |
| T2 | Projektowanie struktury programu – instrukcje, procedury, funkcje | `struktura-programu.md` | 5.1, 5.2 |
| T3 | Algorytmy w postaci schematów blokowych i list kroków | `schematy-blokowe.md` | 5.1 |
| T4 | Analiza programów – struktura danych oraz algorytmy | `analiza-programow.md` | 5.1, 5.6 |
| T5 | Tworzenie schematów algorytmów na potrzeby aplikacji internetowych | `schematy-aplikacji-www.md` | 5.1 |

Treści kodów 5.1 / 5.2 / 5.6 nie ma w repozytorium — przy pisaniu stron przepisz je z dokumentu podstawy, nie z pamięci.

---

## 1. Wymagania 2–6 → tematy

Każde wymaganie ma jeden temat **główny** (tam jest wprowadzone i sprawdzane w karcie) oraz ewentualnie tematy, które je utrwalają.

| Ocena | Wymaganie (skrót, tekst — jak w wymaganiach) | Główny | Utrwala |
| :---: | --- | :---: | :---: |
| 2 | wymienia etapy tworzenia programu komputerowego | T1 | — |
| 2 | odczytuje prosty schemat blokowy i opisuje słowami, co robi algorytm | T3 | T4 |
| 2 | zapisuje prosty algorytm w postaci listy kroków | T3 | T1 (etap „algorytm”) |
| 2 | rozpoznaje w kodzie instrukcję warunkową i pętlę | T2 | T3 |
| 3 | analizuje problem: dane wejściowe, wynik, warunki poprawności | T1 | T5 |
| 3 | stosuje algorytmy poznane na lekcji do typowego zadania | T3 | T4 |
| 3 | stosuje zasady programowania strukturalnego — instrukcje, procedury, funkcje | T2 | T4 |
| 3 | rysuje schemat blokowy z rozgałęzieniem i pętlą, poprawne symbole | T3 | T5 |
| 3 | śledzi działanie cudzego programu, wskazuje, co robi każdy fragment | T4 | T2 |
| 4 | projektuje strukturę programu przed kodowaniem, uzasadnia podział na funkcje | T2 | T5 |
| 4 | przekłada schemat blokowy na kod i odwrotnie | T3 | T5 |
| 4 | analizuje strukturę danych w cudzym programie i ocenia jej trafność | T4 | — |
| 4 | tworzy schematy algorytmów dla konkretnej aplikacji www (np. walidacja formularza) | T5 | — |
| 5 | porównuje dwa rozwiązania tego samego problemu, wskazuje efektywniejsze | T4 | T5 |
| 5 | wykrywa w cudzym algorytmie nieobsłużony przypadek brzegowy | T4 | T5 |
| 5 | projektuje algorytm dla problemu opisanego słownie, bez podpowiedzi co do metody | T5 | T3 (wprowadzenie) |
| 6 | opracowuje i implementuje algorytm spoza programu, z analizą złożoności | zad. 6 A, C | T4 (podstawy) |
| 6 | rozwiązuje zadania algorytmiczne z arkuszy INF.03 z lat poprzednich | zad. 6 B | — |

Wymagania na 6 realizują zadania działowe (sekcja 5), nie karty.

**Obserwacje (rozjazdy temat ↔ wymagania):**

- Dział III nie ma tematu o instrukcjach sterujących, a wymaganie na 2 każe je rozpoznawać → T2 musi je krótko wprowadzić (warunek, pętla), a nie tylko „rozpoznać”.
- „Procedury, funkcje” są też w Dziale V („Funkcje, procedury i obiekty”, 18 godz.) → T2 zostaje na poziomie struktury i podziału (po co funkcja, parametry, wynik), bez zaawansowanych zagadnień. Granicę uzgodnij z planem Działu V.
- Wymaganie 5 „porównuje rozwiązania, efektywniejsze” wymaga choćby intuicji o złożoności (liczba operacji), więc T4 wprowadza ją bez notacji O; notacja O dopiero w zadaniu 6 A.

---

## 2. Plany tematów

Wspólne założenia (wg standardu z `AGENTS.md` sekcja 5): „O tym temacie” z planem 3 lekcji, rozgrzewka (3 pytania), kryteria sukcesu (4–7), sekcje, „Przewiduj”, ćwiczenia ze stopniowanymi podpowiedziami, quiz 7–8 pytań, karta pracy 7–8 zadań + „Samoocena”, 5–8 pytań do banku. Ćwiczenia w **JavaScripcie**, jak w Dziale III: paczka `*-start.zip` rozpakowana do `C:\xampp\htdocs\`, pliki `js/*.js` z miejscami `ZADANIE`, wynik w konsoli (F12). Pliki w paczce — CRLF. Nazwy pól karty: `z<nr>_<nazwa>`, ostatnie zadanie „Samoocena” (`s_…`).

Kontekst z Działu III, do którego wracamy: kolejność tematów — Wprowadzenie → Środowisko → Typy → Deklaracja stałych i zmiennych → Własne typy → Tworzenie własnych typów → Operatory.

### T1. Etapy tworzenia programu komputerowego

**Plan 3 lekcji**

| Lekcja | Treść | Ćw. |
| :---: | --- | --- |
| 1 | Po co etapy: od pomysłu do wdrożenia. Analiza problemu: dane wejściowe, wynik, warunki poprawności; specyfikacja w 5 zdaniach | 1, 2 |
| 2 | Projekt → kodowanie → testowanie → wdrożenie → konserwacja; rodzaje błędów (powrót do Działu III); testy: przypadki typowe i brzegowe | 3, 4, 5 |
| 3 | Cykl wytwarzania na przykładzie małego zlecenia (serwis rowerowy z Działu III); praca w cudzym projekcie: gdzie jesteśmy w cyklu | 6, 7; quiz |

**Ćwiczenia (JS, paczka `etapy-start.zip`)**

1. *Kolejność etapów* (kartka) — ułóż rozsypane etapy, dopasuj produkt każdego etapu (specyfikacja, schemat, kod, raport testów…). **Ocena 2.**
2. *Analiza zlecenia* — z opisu słownego wypisz dane wejściowe, wynik, warunki poprawności (np. rabat w serwisie). **Ocena 3.**
3. *Specyfikacja do testów* — dla gotowej funkcji `rabat(kwota, staly)` w `js/rabat.js` ułóż tabelę testów (typowe + brzegowe) i wykonaj w konsoli. **Ocena 3.**
4. *Gdzie jest błąd?* — trzy usterki w `js/zlecenie.js`: do każdej przypisz etap, w którym powstała (analiza/projekt/kodowanie), i rodzaj (składnia, wykonanie, logika; wracamy do tematu o środowisku). **Ocena 3–4.**
5. *Minimalny cykl* — z opisu uzupełnij `js/mandat.js` (szkielet z `ZADANIE`) po kolei: specyfikacja → test → kod. **Ocena 4.**
6. *Zmiana wymagań* — klient dodaje warunek; wskaż, które etapy trzeba powtórzyć i co się psuje, gdy zacząć od kodowania. **Ocena 4–5.**
7. *Oceń cudzy plan* — dwa plany projektu (jeden bez testów, jeden bez analizy); uzasadnij, który zawiedzie wcześniej. **Ocena 5.**

**Pola karty** (`poziom` = poziom, który pole sprawdza)

| Zad. | Poziom | Pola |
| :---: | --- | --- |
| 1 | konieczne · 2 | tabela `z1_etapy` (etap → produkt) |
| 2 | podstawowe · 3 | tabela `z2_analiza` (dane / wynik / warunki), tekst `z2_blad_zalozenia` |
| 3 | podstawowe · 3 | tabela `z3_testy` (dane, oczekiwany, otrzymany), zrzut `z3_zrzut` |
| 4 | podstawowe i rozszerzające · 3–4 | tabela `z4_bledy` (etap, rodzaj), tekst `z4_czemu` |
| 5 | rozszerzające · 4 | tekst `z5_kod`, zrzut `z5_zrzut` |
| 6 | rozszerzające i dopełniające · 4–5 | tekst `z6_etapy`, tekst `z6_wniosek` |
| 7 | dopełniające · 5 | wybór `z7_plan`, tekst `z7_uzasadnienie` |
| 8 | — | Samoocena `s_zaskoczenie`, `s_wniosek` |

**Rozgrzewka**

1. *Z poprzedniego tematu (Operatory):* Co wypisze w JS `17 / 5`, a co `17 % 5`? → `3.4` i `2`.
2. *Sprzed kilku tygodni (Środowisko):* Który z błędów — składni, wykonania, logiczny — interpreter JS zgłosi dopiero w trakcie działania programu? → wykonania; błąd logiczny nie daje komunikatu wcale.
3. *Dawniejszy temat (Dział II):* Po czym poznasz, że strona przeszła walidację W3C bez błędów? → komunikat „Document checking completed. No errors or warnings to show.” (zweryfikuj uruchomieniem `sprawdz_w3c.py`, nie z pamięci).

**Pytania do banku (6):** (1) kolejność etapów; (2) co jest produktem analizy; (3) który błąd wykryje testowanie, a nie kompilator/interpreter; (4) który zestaw testów zawiera przypadki brzegowe; (5) w którym etapie najtaniej poprawić błąd w wymaganiu; (6) co to jest warunek poprawności wyniku (przykład z kodem `kod`).

---

### T2. Projektowanie struktury programu – instrukcje, procedury, funkcje

**Plan 3 lekcji**

| Lekcja | Treść | Ćw. |
| :---: | --- | --- |
| 1 | Instrukcje: sekwencja, warunek (`if`/`else`), pętla (`for`, `while`); program strukturalny; czytanie kodu | 1, 2 |
| 2 | Procedura a funkcja (w JS: funkcja bez / z `return`), parametry, wartość zwracana, zasięg zmiennych (powrót do deklaracji `let`/`const`) | 3, 4, 5 |
| 3 | Projektowanie przed kodowaniem: podział programu na funkcje, jedna funkcja = jedno zadanie, nazwy, uzasadnienie podziału | 6, 7, 8; quiz |

**Ćwiczenia (JS, paczka `struktura-start.zip`)**

1. *Rozpoznaj konstrukcje* — w `js/kasa2.js` zaznacz (kartka/karta): sekwencję, warunek, pętlę; policz, ile razy wykona się pętla. **Ocena 2.**
2. *Napisz warunek i pętlę* — wypisz zniżkę wg progu; wypisz kolejne nominały (nawiązanie: wydawanie reszty z Operatorów). **Ocena 2–3.**
3. *Funkcja z parametrami* — `kwotaZnizka(cena, procent)`; wywołanie z 3 zestawami. **Ocena 3.**
4. *Procedura czy funkcja?* — klasyfikacja sześciu fragmentów + uzasadnienie (zwraca wartość / robi coś); poprawka funkcji, która „drukuje zamiast zwracać”. **Ocena 3.**
5. *Zasięg* — przewiduj wynik programu ze zmienną w funkcji i poza nią (`let`, `const`, zmienna globalna). **Ocena 3.**
6. *Rozbij monolit* — `js/monolit.js` (jedna długa funkcja 40 wierszy) podziel na funkcje; wynik w konsoli ma pozostać taki sam. **Ocena 4.**
7. *Projekt przed kodem* — dla opisu aplikacji „karta serwisowa roweru” zaproponuj listę funkcji (nazwa, parametry, wynik) bez kodu i uzasadnij podział. **Ocena 4.**
8. *Problematyczny podział* — dwa podziały tego samego programu; wybierz lepszy i wskaż wady drugiego. **Ocena 4–5.**

**Pola karty**

| Zad. | Poziom | Pola |
| :---: | --- | --- |
| 1 | konieczne · 2 | tabela `z1_konstrukcje`, tekst `z1_ile` |
| 2 | konieczne i podstawowe · 2–3 | tekst `z2_kod`, zrzut `z2_zrzut` |
| 3 | podstawowe · 3 | tekst `z3_kod`, tabela `z3_wywolania` |
| 4 | podstawowe · 3 | tabela `z4_klasyfikacja`, tekst `z4_poprawka` |
| 5 | podstawowe · 3 | tabela `z5_wyniki` (przewidziany / uzyskany), tekst `z5_czemu` |
| 6 | rozszerzające · 4 | tekst `z6_funkcje`, zrzut `z6_zrzut` |
| 7 | rozszerzające · 4 | tabela `z7_projekt` (nazwa, parametry, wynik), tekst `z7_uzasadnienie` |
| 8 | dopełniające · 5 | wybór `z8_podzial`, tekst `z8_wady` |
| 9 | — | Samoocena |

**Rozgrzewka**

1. *Z poprzedniego tematu (T1):* Wymień trzy pierwsze etapy tworzenia programu. → analiza, projekt, kodowanie.
2. *Sprzed kilku tygodni (Deklaracja stałych i zmiennych):* Czym różni się `let` od `const` i co się stanie przy próbie zmiany `const`? → `TypeError` w czasie działania.
3. *Dawniejszy temat (Własne typy danych):* Jak odczytasz pole `cena` z obiektu `{nazwa: "dętka", cena: 18}`? → `obiekt.cena`; dziś pole przyda się jako parametr funkcji.

**Pytania do banku (6):** (1) wynik pętli z licznikiem (kod); (2) różnica procedura/funkcja w JS; (3) co zwróci funkcja bez `return` (`undefined`); (4) zasięg `let` w bloku (kod); (5) kiedy podział na funkcje jest trafny; (6) rozpoznanie instrukcji warunkowej i pętli w kodzie.

---

### T3. Algorytmy w postaci schematów blokowych i list kroków

*Zależy od wyboru narzędzia (sekcja 3) — plan jest od narzędzia niezależny, ćwiczenia rysunkowe oznaczone [R].*

**Plan 3 lekcji**

| Lekcja | Treść | Ćw. |
| :---: | --- | --- |
| 1 | Algorytm: cechy (skończoność, jednoznaczność, wynik); lista kroków; odczyt gotowego schematu; symbole | 1, 2, 3 |
| 2 | Rysowanie schematu: rozgałęzienie i pętla; algorytmy z lekcji (max/min, suma, liczba pierwsza, NWD) | 4, 5, 6 |
| 3 | Schemat ↔ kod: przekład w obie strony; test „na sucho” (tabela zmian zmiennych) | 7, 8; quiz |

**Ćwiczenia (JS, paczka `schematy-start.zip`)**

1. *Co robi ten schemat?* — trzy gotowe schematy (obrazy), opisz słowami (np. wartość bezwzględna, suma od 1 do n, największa z trzech). **Ocena 2.**
2. *Lista kroków* — zapisz słowami algorytm „czy liczba jest parzysta” i „największa z trzech”. **Ocena 2.**
3. *Test na sucho* — tabela kolejnych wartości zmiennych dla schematu pętli. **Ocena 2–3.**
4. *Rysuję: rozgałęzienie* [R] — schemat: ocena na świadectwie z liczby punktów. **Ocena 3.**
5. *Rysuję: pętla* [R] — schemat: suma liczb do wpisania 0. **Ocena 3.**
6. *Algorytm z lekcji w kodzie* — `js/nwd.js`, `js/pierwsza.js` (ZADANIE): zakodowane kroki z listy. **Ocena 3.**
7. *Ze schematu do kodu* — dany schemat (obraz) przełóż na funkcję w `js/schemat1.js`. **Ocena 4.**
8. *Z kodu do schematu* — funkcja `js/schemat2.js` → schemat blokowy (wyszukiwanie w tablicy). **Ocena 4.**

**Pola karty**

| Zad. | Poziom | Pola |
| :---: | --- | --- |
| 1 | konieczne · 2 | tekst `z1_a`, `z1_b`, `z1_c` |
| 2 | konieczne · 2 | tekst `z2_lista` |
| 3 | konieczne i podstawowe · 2–3 | tabela `z3_sucho` |
| 4 | podstawowe · 3 | zrzut `z4_schemat`, tekst `z4_symbole` (które symbole i dlaczego) |
| 5 | podstawowe · 3 | zrzut `z5_schemat`, tekst `z5_warunek_konca` |
| 6 | podstawowe · 3 | tekst `z6_kod`, zrzut `z6_zrzut` |
| 7 | rozszerzające · 4 | tekst `z7_kod`, zrzut `z7_zrzut` |
| 8 | rozszerzające · 4 | zrzut `z8_schemat`, tekst `z8_zgodnosc` |
| 9 | — | Samoocena |

**Rozgrzewka**

1. *Z poprzedniego tematu (T2):* Czym różni się funkcja od procedury i co zwróci funkcja bez `return`? → funkcja daje wartość; bez `return` — `undefined`.
2. *Sprzed kilku tygodni (Typy danych):* Co wypisze `typeof "5"` i `typeof 5`? → `string` i `number`.
3. *Dawniejszy temat (Operatory):* Czy `(a > 0 && a < 10)` jest prawdziwe dla `a = 10`? → fałsz (to warunek rozgałęzienia ze schematu).

**Pytania do banku (6):** (1) nazwa symbolu (decyzja/proces/start-koniec/wejście-wyjście — według przyjętego źródła symboli, patrz „Do sprawdzenia”); (2) odczyt wyniku z schematu na danych; (3) cechy algorytmu; (4) która lista kroków jest algorytmem (jednoznaczność, skończoność); (5) pętla bez warunku końca; (6) zgodność kodu ze schematem (kod).

---

### T4. Analiza programów – struktura danych oraz algorytmy

**Plan 3 lekcji**

| Lekcja | Treść | Ćw. |
| :---: | --- | --- |
| 1 | Śledzenie cudzego programu: czytanie, test na sucho, debugger w przeglądarce (powrót do tematu o środowisku) | 1, 2, 3 |
| 2 | Struktura danych w programie: tablica, obiekt, tablica obiektów, wyliczenie; dobór (wyszukiwanie po kluczu → obiekt/`Map`; kolejność → tablica); powtórzenie własnych typów | 4, 5 |
| 3 | Efektywność: liczba operacji; dwa rozwiązania tego samego zadania (wyszukiwanie liniowe i binarne; duplikaty w pętli podwójnej i ze zbiorem); przypadki brzegowe | 6, 7, 8; quiz |

**Ćwiczenia (JS, paczka `analiza-start.zip`)**

1. *Co robi ten program?* — `js/tajemnica1.js`: opisz każdy fragment; przewidź wynik przed uruchomieniem. **Ocena 3.**
2. *Test na sucho* — tabela zmiennych dla `js/tajemnica2.js` (pętla z warunkiem). **Ocena 3.**
3. *Debugger* — `js/tajemnica3.js`: wstaw punkt wstrzymania, odczytaj wartości w trzech iteracjach. **Ocena 3.**
4. *Jaka struktura?* — `js/magazyn.js`: opisz, jakie dane i w jakiej strukturze są trzymane; czy dobrana trafnie. **Ocena 4.**
5. *Zła struktura* — program szuka klienta po numerze w tablicy; zaproponuj zmianę (obiekt/`Map`) i uzasadnij. **Ocena 4.**
6. *Dwa rozwiązania* — `js/duplikaty.js` (A: dwie pętle, B: zbiór); policz porównania (licznik) dla n = 10, 100, 1000; wskaż efektywniejsze. **Ocena 5.**
7. *Przypadek brzegowy* — `js/srednia.js`, `js/maks.js`: znajdź dane, dla których algorytm zawodzi (pusta tablica, same ujemne, jeden element). **Ocena 5.**
8. *Napraw i uzasadnij* — popraw jeden algorytm z ćw. 7 i dopisz test, który wcześniej by go wykrył. **Ocena 5.**

**Pola karty**

| Zad. | Poziom | Pola |
| :---: | --- | --- |
| 1 | podstawowe · 3 | tekst `z1_opis`, tekst `z1_wynik` |
| 2 | podstawowe · 3 | tabela `z2_sucho` |
| 3 | podstawowe · 3 | tabela `z3_wartosci`, zrzut `z3_zrzut` |
| 4 | rozszerzające · 4 | tekst `z4_struktura`, wybór `z4_ocena` |
| 5 | rozszerzające · 4 | tekst `z5_propozycja`, tekst `z5_uzasadnienie` |
| 6 | dopełniające · 5 | tabela `z6_pomiary` (n, A, B), wybór `z6_lepszy`, tekst `z6_wniosek` |
| 7 | dopełniające · 5 | tabela `z7_przypadki` (dane, oczekiwano, jest), tekst `z7_przyczyna` |
| 8 | dopełniające · 5 | tekst `z8_poprawka`, zrzut `z8_zrzut` |
| 9 | — | Samoocena |

**Rozgrzewka**

1. *Z poprzedniego tematu (T3):* Którym symbolem zaznaczysz w schemacie pytanie „czy x > 0?” i ile ma wyjść? → decyzja (romb), dwa wyjścia (tak/nie) — zależnie od przyjętej konwencji.
2. *Sprzed kilku tygodni (Własne typy danych):* Jak zapiszesz w JS listę trzech zleceń, z których każde ma numer i cenę? → tablica obiektów.
3. *Dawniejszy temat (Tworzenie własnych typów):* Czym metoda różni się od zwykłej funkcji? → jest przypisana do obiektu/klasy, ma dostęp do `this`.

**Pytania do banku (7):** (1) wynik śledzonego kodu (kod); (2) ile razy wykona się pętla zagnieżdżona; (3) trafna struktura do wyszukiwania po kluczu; (4) trafna struktura do kolejności; (5) który algorytm potrzebuje mniej porównań; (6) przypadek brzegowy (pusta tablica) — co zwróci kod (kod); (7) czemu wyszukiwanie binarne wymaga danych posortowanych.

---

### T5. Tworzenie schematów algorytmów na potrzeby aplikacji internetowych

**Plan 3 lekcji**

| Lekcja | Treść | Ćw. |
| :---: | --- | --- |
| 1 | Przepływ w aplikacji www: zdarzenie → walidacja → odpowiedź; algorytm walidacji formularza (schemat, kroki, komunikaty); logika oddzielona od DOM | 1, 2, 3 |
| 2 | Algorytmy w aplikacji: filtr/wyszukiwarka tabeli, koszyk (suma, rabat), logowanie (warunki, nie hasła), liczniki; przypadki brzegowe | 4, 5, 6 |
| 3 | Projekt algorytmu dla problemu opisanego słownie — bez podpowiedzi metody; spięcie: schemat → funkcja → formularz | 7, 8; quiz |

**Ćwiczenia (JS, paczka `formularz-start.zip` z formularzem zlecenia)**

1. *Schemat walidacji* [R] — formularz zlecenia (imię, telefon, data): narysuj schemat sprawdzania pól z komunikatami. **Ocena 4.**
2. *Funkcja z schematu* — `js/walidacja.js`: `czyTelefonOk(napis)`; logika bez DOM, test w konsoli. **Ocena 4.**
3. *Podłącz do formularza* — zdarzenie `submit`, wyświetl komunikat; schemat ma pozostać zgodny z kodem. **Ocena 4.**
4. *Koszyk* [R] — algorytm sumy z rabatem progowym; schemat + funkcja. **Ocena 4.**
5. *Wyszukiwarka w tabeli* — filtr po fragmencie nazwy; zaplanuj kroki przed kodem. **Ocena 4.**
6. *Przypadki brzegowe formularza* — pusty napis, same spacje, 9 cyfr z minusami; uzupełnij testy. **Ocena 5.**
7. *Problem słowny* — „system rezerwacji terminów serwisu: dwa zlecenia nie mogą nachodzić na siebie”: samodzielnie lista kroków, schemat, kod, testy brzegowe. **Ocena 5.**
8. *Recenzja cudzego schematu* — schemat z błędem (brak ścieżki dla pustego pola): znajdź i popraw. **Ocena 5.**

**Pola karty**

| Zad. | Poziom | Pola |
| :---: | --- | --- |
| 1 | rozszerzające · 4 | zrzut `z1_schemat`, tekst `z1_komunikaty` |
| 2 | rozszerzające · 4 | tekst `z2_kod`, tabela `z2_testy` |
| 3 | rozszerzające · 4 | zrzut `z3_zrzut`, tekst `z3_zgodnosc` |
| 4 | rozszerzające · 4 | zrzut `z4_schemat`, tekst `z4_kod` |
| 5 | rozszerzające · 4 | tekst `z5_kroki`, zrzut `z5_zrzut` |
| 6 | dopełniające · 5 | tabela `z6_przypadki`, tekst `z6_poprawka` |
| 7 | dopełniające · 5 | tekst `z7_kroki`, zrzut `z7_schemat`, tekst `z7_testy` |
| 8 | dopełniające · 5 | tekst `z8_blad`, zrzut `z8_poprawiony` |
| 9 | — | Samoocena |

**Rozgrzewka**

1. *Z poprzedniego tematu (T4):* Dlaczego pusta tablica jest przypadkiem brzegowym dla „największej liczby”? → nie ma żadnego elementu; wynik nie istnieje.
2. *Sprzed kilku tygodni (Typy danych):* Co zwraca `Number("abc")` i jak to sprawdzić? → `NaN`; `Number.isNaN(...)`.
3. *Dawniejszy temat (Dział II, formularze/walidacja):* Który atrybut HTML wymusza wypełnienie pola? → `required`.

**Pytania do banku (6):** (1) kolejność kroków walidacji; (2) wynik funkcji walidującej (kod); (3) po co oddzielać logikę od DOM; (4) który zestaw danych jest brzegowy dla formularza; (5) co dzieje się, gdy w schemacie brakuje gałęzi „nie”; (6) czy walidacja po stronie klienta wystarcza (nie — powtórzenie po stronie serwera).

---

### Pytania do `docs/assets/egzamin/pytania.json` — zasady wspólne

- Razem ok. 31 pytań (T1: 6, T2: 6, T3: 6, T4: 7, T5: 6). Warunek ze standardu: 5–8 na temat.
- Obecnie bank ma 92 pytania; ostatni `id` z listy to `inf03-php-023`. Walidator wymaga wzorca `inf03-<skrót>-NNN`, więc dla Działu IV: `inf03-alg-001…`.
- `obszar`: **decyzja do podjęcia** — albo dopisać obszar `algorytmy` do `docs/assets/egzamin/obszary.json` (osobna pozycja w trybie treningowym), albo użyć istniejącego `javascript` (bez zmiany pliku obszarów). Rekomendacja: nowy obszar, bo pytania o schematy i etapy nie są „skryptowaniem w przeglądarce”. Czy nowa pozycja nie rozjedzie rozkładu pytań w teście pełnym — sprawdzić w `egzamin.js` przy wdrożeniu.
- `temat` = `dzial-4/<plik>.md`. Poprawne odpowiedzi rozłożone równo (przy 31 pytaniach: 8/8/8/7), poprawna odpowiedź nie bywa regularnie najdłuższa.
- Pytania autorskie, z kodem w polu `kod` tam, gdzie wynik zależy od śledzenia.

### Pliki do utworzenia/zmiany przy wdrożeniu Działu IV (lista, nie robione teraz)

`docs/dzial-4/.nav.yml` (tytuł „Dział IV. Algorytmy i struktura programu”) + 5 stron; `docs/.nav.yml` (dopisać `- dzial-4` przed „Karty pracy”, po `dzial-3`); `docs/index.md` (5 wierszy z „w przygotowaniu” → gotowe; tekst tytułu bez zmian); `docs/karty/index.md` (5 wpisów „Dział IV · …”); `docs/assets/karty/<plik>.json` ×5; `docs/pliki/*-start.zip` ×4–5; `docs/assets/egzamin/pytania.json` (+ ewent. `obszary.json`); linki „Następny/Poprzedni temat” (T1 ↔ Operatory z Działu III).

---

## 3. Schematy blokowe — porównanie narzędzi (bez kont uczniów)

Co sprawdziłem w repozytorium: `mkdocs.yml` ma `pymdownx.superfences` **bez** `custom_fences`, więc blok ```` ```mermaid ```` dziś byłby wyświetlony jako zwykły kod. Zainstalowany `mkdocs-material` ma wersję 9.7.6; w jego paczce JS jest wpisany adres `https://unpkg.com/mermaid@11/dist/mermaid.min.js` (czyli biblioteka ładowana z internetu w momencie, gdy strona ma diagram). Wtyczki `privacy` w projekcie nie ma, więc nic nie jest pobierane lokalnie.

Co sprawdziłem w sieci (wyszukiwanie, nie strony producentów — patrz „Do sprawdzenia”):

| Kryterium | Mermaid w MkDocs | diagrams.net (draw.io) | Flowgorithm |
| --- | --- | --- | --- |
| Konto ucznia | brak (diagram to tekst w kodzie strony) | wg wyników: edytor w przeglądarce bez rejestracji, zapis na urządzeniu | brak informacji o koncie; program lokalny |
| Gdzie działa | na stronie serwisu (do **pokazywania** schematów); uczeń rysujący musiałby mieć osobny edytor/podgląd | przeglądarka; wg producenta także aplikacja desktopowa działająca offline | wg listingów: Windows (XP–11) |
| Licencja | otwarta (Mermaid, Material) — nie sprawdzałem treści licencji | kod: Apache 2.0 (wg projektu); hostowana usługa ma osobną umowę EULA | wg agregatorów „freeware”/„free”, wersja 4.5.0, autor Devin Cook; źródła niezgodne co do nazwy licencji |
| Zależność od internetu | tak — biblioteka z `unpkg.com` przy wyświetleniu strony | zależy od trybu (offline desktop vs. przeglądarka) | nie wynika z wyszukiwania |
| Co daje dydaktycznie | schematy w materiałach czytane przez uczniów, tekst = łatwy diff w Gicie | pełna swoboda rysowania wszystkich symboli, eksport obrazu do karty pracy (zrzut) | tego nie potwierdziłem (patrz niżej) |
| Ryzyko | motyw jasny/ciemny nie przełącza się samoczynnie (wg dyskusji w zgłoszeniach Material); brak CDN w pracowni = diagram nie powstanie | brak wzorca symboli narzuconego z góry — uczeń może narysować poprawnie lub nie | instalacja w pracowni; brak pewności co do wsparcia JS |

Wnioski do decyzji (nie rozstrzygam):

- Mermaid rozwiązuje **pokazywanie** schematów w materiale (T3–T5) i wymaga zmiany `mkdocs.yml` (`custom_fences`), ale nie rozwiązuje **rysowania przez ucznia**.
- diagrams.net / Flowgorithm rozwiązują rysowanie przez ucznia; różnią się tym, że Flowgorithm (jeśli potwierdzi się to, co o nim piszą) uruchamia schemat, a diagrams.net — tylko rysuje.
- Możliwe połączenie: Mermaid w stronach + jedno narzędzie dla ucznia. Wpływa to tylko na ćwiczenia oznaczone [R]; plan reszty jest bez zmian.

---

## 4. Widżet z automatycznym sprawdzaniem funkcji JS — koszt i zysk

**Jak działa wzorzec z `inf-tt`** (sekcja „Konsola Pythona na stronie”): `<div class="py-konsola">` pod blokiem kodu; Pyodide wykonuje kod w workerze; przycisk „✓ Sprawdź” uruchamia testy z JSON-a w znaczniku (`{wejscie, wynik}` dla całego programu, `{kod, wynik}` dla funkcji); porównuje wypisany tekst; limit 10 s; przycisk „Zapisz .py”; szkielet z `# TODO` nie może przechodzić testów, rozwiązanie musi. Nie czytałem reszty pliku (m.in. czy wynik testów zapisuje się w postępie ucznia).

**Odpowiednik w wiai:** `<div class="js-konsola">` + skrypt `docs/assets/js/js-konsola.js` (rejestracja w `mkdocs.yml` w `extra_javascript`) + klasy w `docs/assets/extra.css`. JavaScript wykonuje się natywnie, więc **nie ma ciężkiego środowiska do pobrania** (Pyodide w inf-tt jest największym kosztem, tu go nie ma). Kod ucznia — w Web Workerze z limitem czasu (zabicie workera przy pętli nieskończonej), przechwycone `console.log`, testy `{kod, wynik}`.

**Zysk**

- Natychmiastowa informacja zwrotna w ćwiczeniach na funkcje: T2 (3, 6), T3 (6, 7), T4 (6, 7, 8), T5 (2, 6) — to ok. 10 z 40 ćwiczeń Działu IV. Uczeń nie czeka na sprawdzenie ani nie zakłada, że „działa, bo nie ma błędu”.
- Testy z przypadkami brzegowymi **uczą** wymagania na 5 („wykrywa przypadek brzegowy”): zestaw testów pokazuje, co zawiodło.
- Brak XAMPP i paczek dla ćwiczeń czysto algorytmicznych — mniej problemów z zapisem plików w pracowni.
- Spójne z `inf-tt`: ta sama konwencja `data-nazwa`, `data-wejscie`/testy.

**Koszt**

- Skrypt (~250–400 wierszy JS + CSS — szacunek, nie pomiar) i jego test w prawdziwej przeglądarce (np. Playwright), nie tylko w Node; dopisanie sekcji w `AGENTS.md`; jedna sesja na widżet i jedna na testy ćwiczeń.
- Do każdego ćwiczenia z testami trzeba napisać i sprawdzić testy lokalnie (szkielet nie przechodzi, rozwiązanie przechodzi) — kilkanaście zestawów.
- Testy w publicznym repozytorium ujawniają oczekiwane zachowanie (nie rozwiązanie) — zgodne z zasadą nr 2, ale uczeń może kodować „pod testy”.
- Worker nie ma dostępu do DOM → ćwiczenia z formularzem (T5) nadal wymagają paczki i przeglądarki; widżet sprawdza tylko czyste funkcje (co akurat jest dobrą praktyką: logika oddzielona od DOM).
- Dział III uczy pracy w prawdziwym środowisku (XAMPP, konsola F12, debugger), a egzamin INF.03 jest praktyczny w takim środowisku. Zbyt wiele ćwiczeń „w oknie na stronie” osłabia trening egzaminacyjny → zostawić przynajmniej po jednym ćwiczeniu na temat w paczce.
- Uczeń może wkleić kod z asystenta AI i dostać zielone „✓” bez rozumienia; widżet nie zastępuje karty pracy z uzasadnieniami.

**Wariant minimalny (MVP):** uruchom + testy `{kod, wynik}` + limit czasu + „Zapisz .js”, bez zapisu postępu. Wariant pełny: dodatkowo integracja z `postep.js`/kartą (zielone „✓” odhacza zadanie) — to największa niewiadoma, bo nie czytałem, jak `postep.js` trzyma stan.

**Rekomendacja (decyzja Twoja):** opłaca się w wariancie MVP, jeśli Dział IV ma co najmniej ~10 ćwiczeń na funkcje (ma). Jeśli nie — wszystkie ćwiczenia w paczkach, tak jak w Dziale III, bez widżetu; plan stron jest od tej decyzji niezależny poza oznaczeniem ćwiczeń.

---

## 5. Zadania na ocenę celującą — Dział IV

Dopisane do `narzedzia/zadania6.json` pod kluczem `Dział IV. Algorytmy i struktura programu` (klucz jak nagłówek w `docs/index.md`). JSON sprawdzony (`json.tool`). **Blok w `docs/index.md` nie jest odświeżony** — `zadania6.py` nie uruchamiałem (to zmiana strony); gdy zechcesz: `python narzedzia/zadania6.py docs/index.md`.

| Zad. | Tytuł | Pokrywa wymaganie na 6 | Po temacie |
| :---: | --- | --- | --- |
| A | Algorytm spoza programu — z pomiarem | algorytm spoza programu z analizą złożoności | T4 |
| B | Zadanie algorytmiczne z arkusza INF.03 — na czas | zadania algorytmiczne z arkuszy INF.03 | cały dział |
| C | Algorytm aplikacji — schemat, kod i testy | algorytm spoza programu, zastosowany w aplikacji | T5 |

Nie podaję numerów arkuszy ani treści zadań egzaminacyjnych — uczeń ma je znaleźć sam (jak w zadaniu C z Działu I). Zadania nie zawierają rozwiązań ani kluczy.

---

## Materiały nauczyciela (poza repozytorium)

`../_materialy-nauczycielskie/4TI/` istnieje (scenariusze cykli, klucze, zipy z rozwiązaniami z Działu III). Dla Działu IV zostają tam: scenariusze 5 tematów (tylko na polecenie), klucze do kart (`klucze/*.json`), rozwiązania ćwiczeń i testów widżetu. Nic z tego nie trafia do tego repozytorium.

---

## Do sprawdzenia

1. **Wybór narzędzia do schematów** (Mermaid / diagrams.net / Flowgorithm / kombinacja) — decyzja Twoja; po wyborze sprawdź na stronach producentów: Flowgorithm — aktualna wersja, licencja, czy wykonuje schemat i czy generuje JavaScript, wymagania systemu i uprawnienia instalacji w pracowni; diagrams.net — czy pracownia ma dostęp do edytora w przeglądarce i czy zapis do pliku działa na kontach uczniów; Mermaid — czy w pracowni działa `unpkg.com` (alternatywa: biblioteka lokalnie w `docs/assets/js/`).
2. **Symbole schematów:** do jakiej normy/konwencji przypisać nazwy symboli (T3, pytania do banku). Nie zgaduję numeru normy — podaj źródło używane w klasie albo wskaż, bym je wyszukał.
3. **Efekty INF.03.5.1 / 5.2 / 5.6:** dokładna treść z podstawy programowej (na stronach).
4. **Widżet JS:** decyzja tak/nie i wariant (MVP / pełny); przed pełnym wariantem przeczytać `postep.js` i sekcję `inf-tt` o zapisie wyników.
5. **Obszar pytań:** nowy `algorytmy` w `obszary.json` czy istniejący `javascript`.
6. **Granica T2 ↔ Dział V** (funkcje/procedury): uzgodnić zakres, żeby uniknąć powtórek.
7. **Instrukcje sterujące:** wymaganie na 2 zakłada ich rozpoznawanie, a Dział III ich nie omawia — potwierdź, że T2 ma je wprowadzić.
8. **Odpowiedzi w rozgrzewkach** (np. komunikat walidatora W3C, `NaN`, `TypeError` przy `const`) — przed publikacją sprawdzić uruchomieniem (`node`, `sprawdz_w3c.py`).
9. **Liczba ćwiczeń**: 7–8 na temat to ok. 39 ćwiczeń na 15 godzin — sprawdź, czy mieści się w godzinach (w Dziale III było 6–8 na temat, też po 3 godz.).
10. **Szacunek kosztu widżetu** (250–400 wierszy) jest moją oceną, nie pomiarem.

### Źródła użyte do sekcji 3

- [draw.io — oficjalna strona](https://drawio.com/), [Run draw.io offline](https://drawio.com/doc/faq/offline), [EULA hostowanej aplikacji](https://app.diagrams.net/legal/eula.txt)
- [Flowgorithm — SourceForge](https://sourceforge.net/app/flowgorithm/), [pkgs-win (opis pakietu)](https://pkgs-win.pages.dev/packages/f/DevinCookFlowgorithm)
- [Material for MkDocs — Diagrams (kopia w Debianie)](https://sources.debian.org/src/mkdocs-material/9.6.4-1/docs/reference/diagrams.md)
