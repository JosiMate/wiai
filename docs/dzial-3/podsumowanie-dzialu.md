# Podsumowanie działu III — wycena zlecenia

!!! abstract "O tym temacie"

    **2–3 godziny lekcyjne** · Dział III. Podstawy programowania — środowisko i dane
    · efekt kształcenia **INF.03.5.2** (oraz **INF.03.5.1** i **INF.03.5.5** z tematów działu)

    W dziale III poznałeś środowisko programisty, typy danych, stałe i zmienne,
    własne typy oraz operatory — każdą rzecz osobno. W prawdziwym programie
    działają **razem**. Na tym temacie sam złożysz je w jedną całość: wycenę
    naprawy w serwisie „Szprycha”, a potem to samo w trzech językach.

    Nie ma tu nowej teorii. Jest powtórzenie, ćwiczenia łączące cały dział
    i karta pracy, która pokaże, co już umiesz, a co jeszcze wymaga poprawki.

    ??? abstract "Plan lekcji"

        | Lekcja | Sekcje | Ćwiczenia |
        | :---: | --- | --- |
        | 1 | 1–3: mapa działu, dobór typu, stałe i zmienne | 1, 2 |
        | 2 | 4–5: własne typy i operatory, najczęstsze błędy | 3, 4 |
        | 3 (jeśli masz trzecią godzinę) | czytanie programu w C, projekt własnego typu, quiz | 5, 6; quiz |

        Przy **dwóch** lekcjach zrób ćwiczenia 1–4 i quiz, a ćwiczenia 5 i 6 zostaw
        na ocenę dobrą i bardzo dobrą jako pracę w domu. Kartę pracy wypełniasz
        przez cały temat.

??? rozgrzewka "Na rozgrzewkę — 3 minuty, bez zaglądania"

    Odpowiedz w zeszycie, zanim zaczniesz. Odpowiedzi rozwiń dopiero wtedy,
    gdy wszyscy skończą — nie liczą się do oceny.

    1. **Z poprzedniej lekcji.** Co wypisze w JavaScripcie `"5" + 3`, a co `"5" - 3`?
    2. **Sprzed kilku tygodni.** Czym różni się `const` od `let`?
    3. **Z dawniejszych tematów.** Co robi kompilator, a co debugger?

    ??? success "Odpowiedzi"

        1. `"53"` — `+` z napisem skleja; `2` — `-` zawsze liczy.
        2. Zmiennej zadeklarowanej przez `let` można przypisać nową wartość,
           stałej `const` — nie (próba kończy się błędem `TypeError`).
        3. Kompilator tłumaczy kod źródłowy na kod wykonywalny. Debugger
           pozwala zatrzymać działający program i obejrzeć wartości zmiennych.

!!! success "Kryteria sukcesu — sprawdź się na koniec tematu"

    Po tym temacie:

    1. Dobiorę typ danych do rodzaju informacji (liczba, tekst, prawda/fałsz, wybór z listy) w C, JavaScripcie i PHP.
    2. Zadeklaruję zmienne i stałe w JavaScripcie i PHP i wyjaśnię, po co jest stała.
    3. Zamienię dane z formularza (napisy) na liczby i policzę wynik operatorami arytmetycznymi, relacji i logicznymi.
    4. Zbuduję własny typ — wyliczeniowy i klasę — i zapiszę zlecenia w tablicy.
    5. Wyjaśnię, czym różni się `==` od `===` i na czym polega dynamiczne typowanie.
    6. Obliczę wynik operatorów bitowych i przewidzę, co wypisze krótki program w C.
    7. Zaprojektuję własny typ złożony dla obiektu z dziedziny zadania i uzasadnię wybór typów pól.

---

## 1. Mapa działu

| Temat | Co z niego zabierasz do programu |
| --- | --- |
| Wprowadzenie do programowania | klient wysyła dane, serwer (PHP) je przetwarza, przeglądarka (JavaScript) wyświetla |
| Środowisko programistyczne | edytor, kompilator lub interpreter, debugger; w przeglądarce: konsola ++f12++ |
| Wbudowane typy danych | `char`, `int`, `float`, `double` w C; `number`, `string`, `boolean` w JS; `int`, `float`, `string`, `bool` w PHP |
| Stałe i zmienne | `const` i `let` w JS; `$zmienna`, `define` i `const` w PHP |
| Własne typy danych | typ wyliczeniowy, struktura lub klasa, tablica |
| Operatory | arytmetyczne, relacji, logiczne, bitowe, priorytety |

Wycena zlecenia w „Szprysze” potrzebuje **każdej** z tych rzeczy: dane z formularza
(typy), stawka i VAT (stałe), status zlecenia (typ wyliczeniowy), zlecenie
(klasa), lista zleceń (tablica) i rabat (operatory).

## 2. Dobór typu do informacji

Typ wybierasz od końca: **co chcesz z tą wartością zrobić**?

| Informacja | Przykład | C | JavaScript | PHP |
| --- | --- | --- | --- | --- |
| liczba całkowita (liczysz) | liczba rowerów | `int` | `number` | `int` |
| kwota z groszami | `119.90` | `double` | `number` | `float` |
| tekst | nazwisko klienta | `char[]` (tablica znaków) | `string` | `string` |
| tak / nie | klient stały? | `int` (0 lub 1) | `boolean` | `bool` |
| jedna z kilku możliwości | status zlecenia | `enum` | zamrożony obiekt | `enum` |

Numer telefonu i kod pocztowy to **tekst**, nie liczba: nie dodajesz ich i nie
chcesz stracić zera na początku.

!!! example "Przewiduj"

    Dane z formularza zawsze przychodzą jako napisy. Co wypisze konsola?

    ```js
    console.log("5" + 3, "5" - 3, "5" * "2");
    ```

    ??? success "Przewiduj, potem sprawdź wynik"

        `53 2 10`. Operator `+` z napisem skleja, a `-` i `*` zamieniają napisy
        na liczby. To **dynamiczne typowanie**: typ ma wartość, a nie zmienna,
        więc JavaScript sam zgaduje, co zrobić. Dlatego dane z formularza
        zamieniasz na liczby sam, funkcją `Number(...)`.

## 3. Stałe i zmienne

```js
const STAWKA_GODZ = 80;   // nie zmieni się w programie
const VAT = 0.23;
let rabat = 0;            // może się zmienić
```

W PHP: `const STAWKA_GODZ = 80;` albo `define('STAWKA_GODZ', 80);`, a zmienne
zaczynają się od `$`. Stała chroni przed przypadkową zmianą i nadaje liczbie
nazwę: `* STAWKA_GODZ` mówi więcej niż `* 80`.

!!! example "Przewiduj"

    Co się stanie po uruchomieniu?

    ```js
    const x = 10;
    x = 11;
    ```

    ??? success "Przewiduj, potem sprawdź wynik"

        Konsola zgłosi `TypeError: Assignment to constant variable.` — program
        zatrzyma się w tym wierszu.

## 4. Własne typy i tablice

Status zlecenia ma trzy możliwe wartości, więc nie jest ani liczbą, ani
dowolnym tekstem — to **typ wyliczeniowy**. Zlecenie składa się z numeru,
klienta, kosztu i statusu, więc to **klasa** (w C: struktura). Wiele zleceń
trzymasz w **tablicy**.

| Pojęcie | C | JavaScript | PHP 8.2 |
| --- | --- | --- | --- |
| typ wyliczeniowy | `enum status { … };` | `Object.freeze({ … })` | `enum Status: string { case … }` |
| typ złożony | `struct zlecenie { … };` | `class Zlecenie { … }` | `final class Zlecenie { … }` |
| lista | `struct zlecenie z[3];` | `[ new Zlecenie(…), … ]` | `[ new Zlecenie(…), … ]` |
| właściwość tylko do odczytu | `const` przy zmiennej | `Object.freeze` | `public readonly` |

## 5. Operatory w jednym miejscu

| Zadanie | Operator | Uwaga |
| --- | --- | --- |
| policz | `+ - * / %` | w C `7 / 2` daje `3`, w JavaScripcie `3.5` |
| porównaj | `< <= > >= == !=` | w JS i PHP do porównania **bez** zmiany typu: `===`, `!==` |
| połącz warunki | `&&` <code>&#124;&#124;</code> `!` | `&&` liczy się przed <code>&#124;&#124;</code> |
| bity | `&` <code>&#124;</code> `^ ~ << >>` | `&` liczy się przed <code>&#124;</code>: `5 ` <code>&#124;</code> ` 3 & 2` to `7` |

!!! example "Przewiduj"

    ```js
    console.log(0.1 + 0.2);
    console.log(0.1 + 0.2 === 0.3);
    ```

    ??? success "Przewiduj, potem sprawdź wynik"

        `0.30000000000000004` i `false`. Liczby zmiennoprzecinkowe są zapisane
        dwójkowo i `0.1` nie da się w nich zapisać dokładnie. Liczby
        zmiennoprzecinkowe porównujesz z tolerancją: `Math.abs(a - b) < 0.005`.

## 6. Najczęstsze błędy

| Objaw | Przyczyna | Co zrobić |
| --- | --- | --- |
| `Cena: 119.90200` zamiast sumy | napis z formularza + liczba skleja się | `Number("119.90")` przed dodawaniem |
| `TypeError: Assignment to constant variable.` | zmiana wartości zadeklarowanej przez `const` | zmień na `let` albo nie zmieniaj wartości |
| `ReferenceError: … is not defined` | literówka w nazwie albo zmienna poza zasięgiem | sprawdź pisownię i miejsce deklaracji |
| `false` w `0.1 + 0.2 === 0.3` | błąd zaokrąglenia liczb zmiennoprzecinkowych | porównaj z tolerancją |
| `Cannot modify readonly property Zlecenie::$nr` | zmiana właściwości `readonly` w PHP | zmień wartość tylko w konstruktorze albo zdejmij `readonly` |
| `7 / 2` daje `3` w C | dzielenie dwóch `int` | `(double) 7 / 2` |

---

## Ćwiczenia

Ćwiczenia 1–3 są dla wszystkich. Ćwiczenie 4 jest na ocenę dobrą, 5 — na dobrą,
a 6 — na bardzo dobrą. Ćwiczenia 1, 5 i 6 robisz na kartce albo w karcie pracy,
pozostałe w paczce.

Pobierz paczkę i **rozpakuj katalog `podsumowanie3` do `C:\xampp\htdocs\`** —
ma powstać `C:\xampp\htdocs\podsumowanie3\index.html`. Otwórz ten katalog
w VS Code: **File → Open Folder** (w polskiej wersji: **Plik → Otwórz
folder**). Stronę startową otworzysz pod adresem
`http://localhost/podsumowanie3/`, a wyniki skryptów JavaScript zobaczysz
w konsoli: ++f12++ → **Konsola**.

[:material-folder-zip: Podsumowanie działu III — paczka startowa (.zip)](../pliki/podsumowanie3-start.zip){ .md-button .md-button--primary download="podsumowanie3-start.zip" }

### :material-console: Ćwiczenie 1 — jaki typ?

Na kartce albo w karcie pracy wpisz typ w C, JavaScripcie i PHP (jak w tabeli z sekcji 2)
dla każdej informacji z serwisu „Szprycha”.

| Nr | Informacja |
| :---: | --- |
| a | liczba rowerów w serwisie |
| b | cena naprawy z groszami |
| c | nazwisko klienta |
| d | czy klient jest stały |
| e | numer telefonu klienta |
| f | status zlecenia (przyjęte, w naprawie, gotowe) |

??? tip "Podpowiedź 1"

    Zapytaj: czy będę z tą wartością liczyć? Jeśli nie, to prawdopodobnie tekst.

??? tip "Podpowiedź 2"

    W C nie ma osobnego typu logicznego w podstawowym zakresie — użyj `int`
    (0 lub 1). Kwoty z groszami to typ zmiennoprzecinkowy.

??? tip "Podpowiedź 3"

    Wiersz e: telefon to tekst. Wiersz f: skończona lista możliwości to typ
    wyliczeniowy.

### :material-console: Ćwiczenie 2 — wycena naprawy

Otwórz `js/wycena.js` i uzupełnij miejsca oznaczone `ZADANIE`:

1. Zadeklaruj stałe `STAWKA_GODZ` (80) i `VAT` (0.23).
2. Zamień trzy napisy z formularza na liczby i sprawdź `typeof` każdej z nich.
3. Policz robociznę, netto, rabat i brutto. Rabat 10% dostaje stały klient
   (co najmniej 5 wizyt) **i** przy netto co najmniej 300 zł.
   Ma wyjść: `Robocizna: 200.00 zł`, `Netto: 319.90 zł`, `Rabat: 31.99 zł`, `Brutto: 354.13 zł`.
4. Sprawdź, co wypisze `0.1 + 0.2 === 0.3`, i dopisz porównanie z tolerancją.

??? tip "Podpowiedź 1"

    `const godziny = Number(godzinyForm);` — tak samo dla pozostałych dwóch.

??? tip "Podpowiedź 2"

    Rabat: `(wizyty >= 5 && netto >= 300) ? netto * 0.1 : 0`.

??? tip "Podpowiedź 3"

    `brutto = (netto - rabat) * (1 + VAT)`. Nawiasy są potrzebne — bez nich
    mnożenie wykona się przed odejmowaniem. Wypisz przez `.toFixed(2)`.

### :material-console: Ćwiczenie 3 — zlecenia w JavaScripcie

Otwórz `js/zlecenie.js`. Typ wyliczeniowy `Status`, klasa `Zlecenie` i tablica
`zlecenia` już są. Uzupełnij `ZADANIE 1–4`:

1. Dopisz metodę `gotowe()`.
2. Wypisz w pętli opis każdego zlecenia.
3. Policz sumę kosztów zleceń gotowych: `Suma gotowych: 560 zł`.
4. Znajdź najdroższe zlecenie: `Najdroższe: #1046 Kowalski`.

??? tip "Podpowiedź 1"

    `gotowe() { return this.status === Status.GOTOWE; }` — wewnątrz klasy
    do właściwości odwołujesz się przez `this`.

??? tip "Podpowiedź 2"

    `for (const z of zlecenia) { console.log(z.opis()); }`

??? tip "Podpowiedź 3"

    Zmienna pomocnicza `let max = zlecenia[0];`, w pętli: jeśli `z.koszt > max.koszt`,
    to `max = z`.

### :material-console: Ćwiczenie 4 — to samo w PHP :material-plus-circle: **rozszerzenie**

Na ocenę dobrą. Otwórz `zlecenie.php` i uzupełnij `ZADANIE 1–4`. Wynik zobaczysz
pod adresem `http://localhost/podsumowanie3/zlecenie.php`.

1. Wypisz opis każdego zlecenia (pętla `foreach`).
2. Policz sumę gotowych: `Suma gotowych: 560,00 zł`.
3. Zbuduj tablicę asocjacyjną: status → liczba zleceń, i wypisz ją.
4. Spróbuj zmienić `nr` pierwszego zlecenia, zapisz komunikat błędu
   i wyjaśnij, czemu status można zmienić, a numer nie.

??? tip "Podpowiedź 1"

    Wartość statusu odczytasz przez `$z->status->value`; porównanie
    `$z->status === Status::Gotowe`.

??? tip "Podpowiedź 2"

    Zliczanie: `$liczby[$klucz] = ($liczby[$klucz] ?? 0) + 1;`

??? tip "Podpowiedź 3"

    Komunikat zaczyna się od `Cannot modify readonly property`. Status nie
    ma `readonly`, numer — ma.

### :material-console: Ćwiczenie 5 — przeczytaj program w C :material-plus-circle: **rozszerzenie**

Na ocenę dobrą. Program `c/zlecenie.c` tylko czytasz. W karcie pracy
**najpierw** zapisz, co wypisze każdy z siedmiu wierszy `printf`, dopiero
potem sprawdź w kompilatorze online (np. godbolt.org).

??? tip "Podpowiedź 1"

    Wartości `enum` to kolejne liczby od 0: `PRZYJETE` = 0, `W_NAPRAWIE` = 1.

??? tip "Podpowiedź 2"

    `(int) suma / 4` — rzutowanie wykonuje się przed dzieleniem, a dzielenie
    dwóch `int` odcina część ułamkową.

??? tip "Podpowiedź 3"

    `unsigned char` mieści 0–255. Wiersz 7: operator `&` liczy się przed `|`.

### :material-console: Ćwiczenie 6 — zaprojektuj własny typ :material-star: **dopełnienie**

Na ocenę bardzo dobrą. Serwis „Szprycha” chce zapisywać **rowery klientów**.
Zaprojektuj typ złożony `Rower` z co najmniej pięcioma polami (np. numer ramy,
marka, rok produkcji, rozmiar koła, czy jest elektryczny). W karcie pracy
wypełnij tabelę: pole → typ w C → typ w JavaScripcie albo PHP → **uzasadnienie**
(zakres wartości, pamięć, czy będziesz liczyć). Dodaj jeden przykład, w którym
mniejszy typ w C wystarcza, i jeden, w którym byłby błędem.

??? tip "Podpowiedź 1"

    Rok produkcji mieści się w `int`; czy ktoś będzie go dodawał?

??? tip "Podpowiedź 2"

    Rozmiar koła w calach (np. 28) mieści się w `unsigned char` (0–255).

??? tip "Podpowiedź 3"

    Numer ramy często zawiera litery i zera na początku — to nie jest liczba.

---

## Sprawdź się

Test z natychmiastową odpowiedzią. **Nie jest oceniany i nic nie wysyła.**

<div class="quiz" markdown="0">
<script type="application/json">
[
 {
  "pytanie": "Które słowo w JavaScripcie deklaruje stałą?",
  "opcje": ["var", "let", "const", "static"],
  "poprawna": 2,
  "wyjasnienie": "const tworzy stałą — próba przypisania nowej wartości kończy się błędem TypeError. let tworzy zmienną."
 },
 {
  "pytanie": "Co wypisze w JavaScripcie console.log(\"5\" - 3)?",
  "opcje": ["53", "2", "NaN", "TypeError"],
  "poprawna": 1,
  "wyjasnienie": "Operator - zawsze liczy, więc napis \"5\" zamienia się na liczbę. Dopiero + z napisem skleja."
 },
 {
  "pytanie": "Dlaczego w JavaScripcie 0.1 + 0.2 === 0.3 daje false?",
  "opcje": [
   "Operator + w JavaScripcie ma błąd w dodawaniu",
   "Operator + skleja liczby jak napisy i dlatego wynik jest inny",
   "Wynik zawsze zaokrągla się w dół do jednego miejsca po przecinku",
   "Liczby zapisane dwójkowo nie przedstawiają 0.1 dokładnie, więc wynik jest nieco inny"
  ],
  "poprawna": 3,
  "wyjasnienie": "Wynik to 0.30000000000000004. Liczby zmiennoprzecinkowe porównuje się z tolerancją: Math.abs(a - b) < 0.005."
 },
 {
  "pytanie": "Ile wynosi w C wyrażenie 5 | 3 & 2?",
  "opcje": ["7", "6", "3", "0"],
  "poprawna": 0,
  "wyjasnienie": "Operator & ma wyższy priorytet niż |. Najpierw 3 & 2 = 2, potem 5 | 2 = 7."
 },
 {
  "pytanie": "Co zgłosi PHP przy próbie zmiany właściwości zadeklarowanej jako public readonly po utworzeniu obiektu?",
  "opcje": [
   "Nic — zmiana zostanie po cichu zignorowana",
   "Tylko ostrzeżenie Warning, a wartość się zmieni",
   "Błąd Cannot modify readonly property",
   "Właściwość zostanie usunięta z obiektu"
  ],
  "poprawna": 2,
  "wyjasnienie": "Właściwość readonly można ustawić tylko raz, w klasie. Każda późniejsza zmiana kończy się błędem Error."
 },
 {
  "pytanie": "Który operator w JavaScripcie porównuje wartości bez zmiany ich typu?",
  "opcje": ["==", "===", "=>", "&&"],
  "poprawna": 1,
  "wyjasnienie": "=== zwraca true tylko wtedy, gdy zgadzają się wartość i typ. == najpierw zmienia typy: 0 == \"\" daje true."
 },
 {
  "pytanie": "Na czym polega dynamiczne typowanie w JavaScripcie i PHP?",
  "opcje": [
   "Typ zmiennej jest ustalany przez kompilator i nigdy się nie zmienia",
   "Każda zmienna musi mieć typ podany w deklaracji, inaczej program się nie uruchomi",
   "Typ zmiennej zależy od jej nazwy: nazwa z prefiksem $ jest zawsze liczbą",
   "Typ ma wartość, więc ta sama zmienna może w trakcie działania przechowywać różne typy"
  ],
  "poprawna": 3,
  "wyjasnienie": "To wygodne, ale ryzykowne: \"5\" + 3 daje w JavaScripcie \"53\", a w PHP 8 — ten sam zapis, inny wynik."
 },
 {
  "pytanie": "Ile wypisze w C: unsigned char licznik = 250; licznik += 10; printf(\"%d\", licznik);?",
  "opcje": ["4", "260", "0", "Błąd kompilacji"],
  "poprawna": 0,
  "wyjasnienie": "unsigned char mieści 0–255. Wynik 260 przekracza zakres, więc zostaje reszta z dzielenia przez 256, czyli 4."
 },
 {
  "pytanie": "Który typ w C najlepiej nadaje się do przechowania kwoty 119.90 zł?",
  "opcje": ["char", "int", "double", "enum"],
  "poprawna": 2,
  "wyjasnienie": "Kwota z groszami to liczba ułamkowa, więc potrzebujesz typu zmiennoprzecinkowego: float lub double."
 },
 {
  "pytanie": "Który zapis deklaruje stałą w PHP?",
  "opcje": ["let STAWKA = 80;", "const STAWKA = 80;", "$STAWKA := 80;", "final $STAWKA = 80;"],
  "poprawna": 1,
  "wyjasnienie": "W PHP stałą tworzy const (albo funkcja define). Zmienne zaczynają się od $ i dostają wartość przez =."
 }
]
</script>
</div>

---

## Karta pracy

Z tego tematu oddajesz **kartę pracy** w formacie Word. Kartę wypełniaj w trakcie ćwiczeń: wpisuj przewidywania **przed** uruchomieniem kodu, a wyniki i wnioski — po wykonaniu.

<div class="kp-podsumowanie" data-karta="podsumowanie-dzialu-3"></div>

<span id="karta" class="kp-kotwica"></span>

???+ karta "Rozwiń kartę pracy"

    !!! info "Twoje odpowiedzi zostają na twoim komputerze"

        Formularz niczego nie wysyła. Plik Worda powstaje dopiero po kliknięciu
        przycisku. Wyczyszczenie danych przeglądarki usunie odpowiedzi — kiedy
        skończysz, pobierz plik.

    <div class="karta-pracy" data-karta="podsumowanie-dzialu-3"></div>

### Jak ją oddać

1. Pobierz kartę pracy przyciskiem pod formularzem na tej stronie.
2. Plik `.docx` dołącz w **Dzienniku VULCAN → Zadania domowe**, w zadaniu
   *Podsumowanie działu III — karta pracy*.

---

Poprzedni temat: [Operatory arytmetyczne, bitowe, logiczne oraz relacji](operatory.md).

!!! info "Materiały uzupełniające"

    - Zmienne i typy w JavaScripcie (po polsku): [developer.mozilla.org/pl/docs/Learn/JavaScript/First_steps/Variables](https://developer.mozilla.org/pl/docs/Learn/JavaScript/First_steps/Variables)
    - Typy w PHP (po polsku): [php.net/manual/pl/language.types.php](https://www.php.net/manual/pl/language.types.php)
    - Typy wyliczeniowe w PHP (po polsku): [php.net/manual/pl/language.enumerations.php](https://www.php.net/manual/pl/language.enumerations.php)
