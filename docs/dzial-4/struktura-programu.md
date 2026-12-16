# Projektowanie struktury programu — instrukcje, procedury, funkcje

!!! abstract "O tym temacie"

    **3 godziny lekcyjne** · Dział IV. Algorytmy i struktura programu
    · efekty kształcenia **INF.03.5.1** i **INF.03.5.2**

    W poprzednim temacie ustaliłeś, że po analizie przychodzi **projekt**.
    Tu robisz jego pierwszy krok: uczysz się, z czego składa się program
    pisany **strukturalnie** — z trzech rodzajów instrukcji (sekwencji,
    warunku i pętli) — i jak zebrać je w **funkcje**, z których każda robi
    jedną rzecz.

    Program, który działa, to dopiero połowa sukcesu. Drugą połową jest
    program, który da się przeczytać, sprawdzić fragment po fragmencie
    i zmienić, gdy klient zmieni zdanie. Na koniec dostaniesz „monolit” —
    jedną długą funkcję — i podzielisz go tak, żeby wynik został ten sam.

    ??? abstract "Plan trzech lekcji"

        | Lekcja | Sekcje | Ćwiczenia |
        | :---: | --- | --- |
        | 1 | 1: instrukcje — sekwencja, warunek, pętla; program strukturalny | 1–2 |
        | 2 | 2–3: funkcje i procedury, parametry, wartość zwracana, zasięg zmiennych | 3–5 |
        | 3 | 4–5: projektowanie podziału na funkcje, najczęstsze błędy | 6–8, quiz |

??? rozgrzewka "Na rozgrzewkę — 3 minuty, bez zaglądania"

    Odpowiedz w zeszycie, zanim zaczniesz nowy temat. Odpowiedzi rozwiń
    dopiero wtedy, gdy wszyscy skończą — nie liczą się do oceny.

    1. **Z poprzedniego tematu (Etapy tworzenia programu).** Wymień trzy
       pierwsze etapy tworzenia programu.
    2. **Sprzed kilku tygodni (Deklaracja stałych i zmiennych).** Czym różni
       się `let` od `const` i co się stanie, gdy spróbujesz zmienić wartość
       zadeklarowaną przez `const`?
    3. **Z dawniejszych tematów (Własne typy danych).** Jak odczytasz pole
       `cena` z obiektu `{ nazwa: "dętka", cena: 18 }`?

    ??? success "Odpowiedzi"

        1. Analiza, projekt, kodowanie (potem testowanie, wdrożenie
           i konserwacja).
        2. `let` pozwala zmieniać wartość zmiennej, `const` — nie. Próba
           zmiany stałej kończy się błędem wykonania:
           `TypeError: Assignment to constant variable.`
        3. `obiekt.cena` — wartość `18`. Takie pole za chwilę przekażesz do
           funkcji jako parametr.

!!! success "Kryteria sukcesu — sprawdź się na koniec tematu"

    Po tym temacie:

    1. Rozpoznam w kodzie sekwencję, instrukcję warunkową i pętlę i policzę, ile razy wykona się pętla.
    2. Napiszę instrukcję warunkową z kilkoma gałęziami i pętlę przechodzącą po tablicy.
    3. Napiszę funkcję z parametrami, która zwraca wartość, i wywołam ją z różnymi danymi.
    4. Odróżnię procedurę (robi coś) od funkcji (oblicza i zwraca) i poprawię funkcję, która „drukuje zamiast zwracać”.
    5. Przewidzę, gdzie zmienna jest widoczna, a gdzie zgłosi błąd.
    6. Podzielę długą funkcję na mniejsze tak, żeby wynik programu się nie zmienił.
    7. Zaprojektuję listę funkcji dla opisanej aplikacji i uzasadnię podział.

---

## 1. Instrukcje — z czego składa się program

Każdy program, nawet bardzo duży, da się zbudować z trzech rodzajów
konstrukcji. Na tym polega **programowanie strukturalne**.

| Konstrukcja | Co robi | Zapis w JavaScripcie |
| --- | --- | --- |
| **Sekwencja** | wykonuje instrukcje jedna po drugiej, od góry do dołu | kolejne wiersze |
| **Warunek** (rozgałęzienie) | wybiera, którą część kodu wykonać, zależnie od wyniku sprawdzenia | `if`, `else if`, `else` |
| **Pętla** (iteracja) | powtarza fragment kodu, dopóki warunek jest spełniony | `for`, `while` |

### Sekwencja

```js
const cena = 90;
const ile = 2;
const razem = cena * ile;
console.log("Razem: " + razem + " zł");
```

Kolejność ma znaczenie: zamiana wierszy `const razem` i `console.log` skończyłaby
się błędem, bo `razem` nie istniałoby w chwili wypisywania.

### Warunek

```js
if (kwota >= 200) {
  console.log("Zniżka 10%");
} else if (kwota >= 100) {
  console.log("Zniżka 5%");
} else {
  console.log("Brak zniżki");
}
```

Warunki sprawdzane są **od góry**. Wykona się pierwsza gałąź, której warunek jest
prawdziwy, a pozostałe są pomijane. Dlatego próg 200 zł stoi nad progiem
100 zł — odwrotna kolejność sprawiłaby, że 250 zł dostałoby tylko 5%.

### Pętla

Pętla `for` jest wygodna, gdy wiadomo, ile razy powtarzać; pętla `while` —
gdy powtarzasz **dopóki** coś jest spełnione:

```js
for (let i = 0; i < ceny.length; i++) {   // od 0 do ostatniego elementu tablicy
  suma += ceny[i];
}

let reszta = 3;
while (reszta > 0) {                       // dopóki zostało coś do wydania
  reszta--;
}
```

Pętla `for` ma w nawiasie trzy części: **start** (`let i = 0`), **warunek
kontynuacji** (`i < ceny.length`) i **krok** (`i++`). Najczęstszy błąd to
pomyłka o jeden: `<=` zamiast `<` albo start od 1 zamiast od 0.

!!! example "Przewiduj"

    Ile razy wykona się ciało tej pętli?

    ```js
    let n = 0;
    for (let i = 2; i <= 8; i += 3) {
      n++;
    }
    console.log(n);
    ```

    ??? success "Przewiduj, potem sprawdź wynik"

        **3.** Zmienna `i` przyjmuje kolejno wartości 2, 5 i 8; dla 11
        warunek `i <= 8` jest już fałszywy. Przy `i = 8` pętla jeszcze
        się wykonuje, bo użyto `<=`.

### Dlaczego tylko trzy?

Programowanie strukturalne mówi: każdy fragment programu ma **jedno wejście
i jedno wyjście** i jest zbudowany z sekwencji, warunków i pętli (a część
z nich zamyka się w funkcjach). Dzięki temu możesz czytać kod od góry do dołu,
nie skacząc po całym pliku. To ta sama myśl, którą zobaczysz na schematach
blokowych w następnym temacie.

---

## 2. Funkcje i procedury

Gdy ten sam fragment kodu potrzebny jest w kilku miejscach albo gdy program
robi się za długi, wydzielasz go do **funkcji**: nadajesz mu nazwę i wywołujesz
po nazwie.

```js
function kwotaZnizka(cena, procent) {   // cena i procent to PARAMETRY
  return cena * procent / 100;           // return zwraca WYNIK
}

const znizka = kwotaZnizka(200, 10);     // 200 i 10 to ARGUMENTY wywołania
console.log(znizka);                     // 20
```

- **Parametry** to nazwy w nawiasie przy definicji funkcji. **Argumenty** to
  wartości, które podajesz przy wywołaniu.
- **`return`** kończy działanie funkcji i oddaje wynik temu, kto ją wywołał.

### Procedura a funkcja

W wielu językach rozróżnia się dwa rodzaje podprogramów:

| | Procedura | Funkcja |
| --- | --- | --- |
| Po co | **robi coś** (wypisuje, zapisuje, zmienia dane) | **oblicza** i oddaje wynik |
| Wartość zwracana | brak | jest |
| Przykład | `pokazCene(cena)` — wypisuje w konsoli | `brutto(netto)` — zwraca kwotę |

JavaScript **nie ma oddzielnego słowa** na procedurę: jedno i drugie piszesz
jako `function`. Funkcja bez `return` (albo z samym `return;`) po prostu
zwraca wartość `undefined`, i to jest w praktyce procedura. Rozróżnienie
jest jednak ważne w projektowaniu: **funkcja, która coś liczy, powinna wynik
zwracać, a nie wypisywać**. Wypisaną liczbę widzi człowiek, ale nie może jej
użyć żaden inny fragment programu.

!!! example "Przewiduj"

    Co wypiszą dwa poniższe wiersze?

    ```js
    function a(x) { x * 2; }
    function b(x) { return x * 2; }
    console.log(a(4), b(4));
    ```

    ??? success "Przewiduj, potem sprawdź wynik"

        **`undefined 8`.** W funkcji `a` wyrażenie `x * 2` zostało policzone
        i wyrzucone — bez `return` nikt nie dostaje wyniku. To bardzo
        częsty błąd: funkcja „działa”, ale zwraca `undefined`, a dalsze
        obliczenia dają `NaN`.

### Co jeśli brakuje argumentu

Za parametr, którego nie podano, JavaScript podstawia `undefined`, nie zgłasza
błędu. Wywołanie `kwotaZnizka(200)` da `NaN`, bo `200 * undefined / 100` to
`NaN`. Do funkcji warto więc podawać dokładnie tyle argumentów, ile ma
parametrów.

---

## 3. Zasięg zmiennych

**Zasięg** to miejsce w programie, w którym zmienna jest widoczna. Znasz już
`let` i `const` z tematu o deklaracjach — oba mają zasięg **blokowy**:
zmienna istnieje tylko w bloku `{ … }`, w którym ją zadeklarowano, i w blokach
wewnątrz niego.

```js
const VAT = 0.23;                    // zasięg całego pliku — widać ją w funkcjach

function brutto(netto) {
  const wynik = netto * (1 + VAT);   // wynik widoczny tylko w tej funkcji
  return wynik;
}

console.log(brutto(100));            // 123
// console.log(wynik);               // ReferenceError: wynik is not defined
```

Zasady do zapamiętania:

1. Zmienna zadeklarowana **wewnątrz** funkcji nie istnieje na zewnątrz niej.
2. Funkcja może **odczytać** zmienną z zewnątrz (jak `VAT` wyżej), ale lepiej
   przekazywać dane **parametrami**: funkcja z parametrami jest zrozumiała
   bez czytania reszty programu.
3. Parametr to osobna zmienna: zmiana parametru wewnątrz funkcji **nie zmienia**
   zmiennej, której wartość przekazano (dla liczb i napisów).
4. Zmienna z `let` w pętli `for` żyje tylko w tej pętli.

!!! example "Przewiduj"

    Co wypisze poniższy program?

    ```js
    for (let i = 0; i < 3; i++) { }
    console.log(i);
    ```

    ??? success "Przewiduj, potem sprawdź wynik"

        **`ReferenceError: i is not defined`.** Zmienna `i` została
        zadeklarowana w nagłówku pętli i poza nią nie istnieje. Błąd
        zatrzymuje program, więc wiersz po pętli się nie wykona.

---

## 4. Projektowanie podziału na funkcje

Po analizie (co program ma robić) i przed kodowaniem (jak to zapisać)
decydujesz, **z jakich funkcji** zbudujesz program. Dobry podział ma cztery cechy:

1. **Jedna funkcja — jedno zadanie.** Jeśli opisując funkcję, musisz użyć
   słowa „i” („liczy rabat **i** drukuje paragon”), to prawdopodobnie są
   dwie funkcje.
2. **Nazwa mówi, co funkcja robi.** `rabatIlosciowy(netto, rowery)` jest
   lepsze niż `przetworz()` albo `funkcja1()`. Funkcje liczące najlepiej nazywać
   rzeczownikiem lub pytaniem (`sumaNetto`, `czyStaly`), a procedury —
   czasownikiem (`drukujParagon`).
3. **Funkcja bierze dane parametrami, a wynik zwraca.** Nie czyta ukrytych
   zmiennych z całego programu i nie ma „efektów ubocznych” ukrytych
   w środku.
4. **Funkcję da się sprawdzić osobno.** Jeśli możesz napisać dla niej test
   w tabeli z poprzedniego tematu (dane → oczekiwany wynik), podział jest
   trafny.

### Jak projektować na papierze

Dla każdej funkcji zapisz trzy rzeczy: **nazwę**, **parametry** i **wynik**.
Na przykład dla wyceny zlecenia w „Szprysze”:

| Funkcja | Parametry | Wynik |
| --- | --- | --- |
| `daneSaPoprawne` | `uslugi` | `true` / `false` |
| `sumaNetto` | `uslugi` | kwota w zł |
| `rabatIlosciowy` | `netto`, `rowery` | kwota rabatu w zł |
| `doplataEkspres` | `ekspres` | 30 albo 0 |
| `drukujParagon` | klient, usługi i kwoty | nic (wypisuje w konsoli) |

Taka tabelka to **projekt** — zajmuje pięć minut i oszczędza godziny
poprawiania. Zobacz, że `drukujParagon` to jedyna procedura, a pozostałe są
funkcjami liczącymi, które da się przetestować bez patrzenia na konsolę.

!!! quote "Zasada, którą warto zapamiętać"

    Dzielisz program nie dlatego, że jest długi, ale dlatego, że składa się
    z kilku **różnych zadań**. Dziesięć wierszy z trzema zadaniami
    jest gorsze niż trzydzieści wierszy w trzech funkcjach.

---

## 5. Najczęstsze błędy

| Objaw | Przyczyna | Co zrobić |
| --- | --- | --- |
| Funkcja zwraca `undefined`, a dalej pojawia się `NaN` | brak `return` — funkcja wynik tylko wypisuje albo oblicza i gubi | dodaj `return`; wypisywanie zostaw wywołującemu |
| `ReferenceError: … is not defined` | zmienna użyta poza zasięgiem, w którym ją zadeklarowano | przekaż wartość parametrem albo zadeklaruj zmienną w odpowiednim bloku |
| Pętla wykonuje się o jeden raz za dużo lub za mało | `<=` zamiast `<`, zły start lub krok | rozpisz pierwszy i ostatni obieg na kartce |
| Pętla `while` nigdy się nie kończy | w ciele pętli nic nie zmienia warunku | dodaj krok, np. `reszta--`; w razie zawieszenia zamknij kartę |
| Warunki w `else if` w złej kolejności | pierwszy prawdziwy warunek przesłania pozostałe | ustaw je od najostrzejszego (np. od największego progu) |
| `NaN` po wywołaniu funkcji | podano za mało argumentów — brakujący parametr to `undefined` | sprawdź, czy liczba argumentów równa się liczbie parametrów |
| Funkcja `przetworz()` ma 60 wierszy | wiele zadań w jednej funkcji | wypisz zadania i wydziel każde do osobnej funkcji |

---

## Ćwiczenia

Pobierz paczkę i **rozpakuj katalog `struktura` do `C:\xampp\htdocs\`** — ma
powstać `C:\xampp\htdocs\struktura\index.html`. Otwórz ten katalog w VS Code:
**File → Open Folder** (w polskiej wersji: **Plik → Otwórz folder**).
Wyniki zobaczysz w konsoli (**F12**).

[:material-folder-zip: Struktura — paczka startowa (.zip)](../pliki/struktura-start.zip){ .md-button .md-button--primary download="struktura-start.zip" }

Ćwiczenia 1–2 są dla wszystkich, 3–5 także, a ćwiczenia 6–7 są na ocenę 4.
Ćwiczenie 8 jest na oceny 4–5.

### :material-console: Ćwiczenie 1 — rozpoznaj konstrukcje

Przeczytaj `js/kasa2.js` (nie zmieniaj go). Fragmenty są oznaczone
komentarzami A–D. W karcie pracy wpisz, jaką konstrukcją jest każdy z nich
(sekwencja, warunek, pętla `for`, pętla `while`), i policz, ile razy wykona się
każda pętla. Potem odśwież stronę i sprawdź w konsoli.

??? tip "Podpowiedź 1"

    Szukaj słów kluczowych: `if`, `for`, `while`. Wiersze bez nich to sekwencja.

??? tip "Podpowiedź 2"

    Pętla `for` przechodzi po tablicy `ceny`. Ile ma elementów?

??? tip "Podpowiedź 3"

    Pętla `while` startuje z `reszta = 3` i w każdym obiegu zmniejsza ją o 1.
    Wykona się dla 3, 2 i 1.

### :material-console: Ćwiczenie 2 — warunek i pętla

W `js/znizki.js` uzupełnij oba miejsca `ZADANIE`: instrukcję `if / else if /
else` dla zniżek (od 200 zł — 10%, od 100 zł — 5%, poniżej — brak) i pętlę
wypisującą nominały. Sprawdź warunek dla kwot 80, 100, 199 i 200. Wklej kod
do karty pracy i zrób zrzut konsoli.

??? tip "Podpowiedź 1"

    Zacznij od największego progu: `if (kwota >= 200)`.

??? tip "Podpowiedź 2"

    Dla pętli: `for (const n of nominaly) { … }` albo `for (let i = 0; …)`.

??? tip "Podpowiedź 3"

    ```js
    if (kwota >= 200) { … } else if (kwota >= 100) { … } else { … }
    for (const n of nominaly) { console.log(n + " zł"); }
    ```

### :material-console: Ćwiczenie 3 — funkcja z parametrami

W `js/funkcje.js` napisz funkcję `kwotaZnizka(cena, procent)`, która **zwraca**
kwotę zniżki, i wywołaj ją trzy razy: `(200, 10)`, `(120, 25)`, `(80, 5)`.
W karcie wpisz kod funkcji i tabelę: wywołanie → wynik. Spodziewane wyniki to
20, 30 i 4.

??? tip "Podpowiedź 1"

    Funkcja ma mieć `return`. Niczego nie wypisujesz w jej środku.

??? tip "Podpowiedź 2"

    Zniżka to `cena * procent / 100`.

??? tip "Podpowiedź 3"

    ```js
    function kwotaZnizka(cena, procent) { return cena * procent / 100; }
    console.log(kwotaZnizka(200, 10));
    ```

### :material-console: Ćwiczenie 4 — procedura czy funkcja?

Plik `js/klasyfikacja.js` zawiera sześć funkcji `a`–`f`. Dla każdej wpisz
w karcie: **procedura** czy **funkcja** i jedno zdanie uzasadnienia (czy zwraca
wartość, czy coś robi). Potem popraw `f`, która „drukuje zamiast zwracać”,
tak żeby ostatni wiersz wypisał `Razem po zwiększeniu: 10`.

??? tip "Podpowiedź 1"

    Szukaj słowa `return`. Jeśli go nie ma, funkcja zwraca `undefined`.

??? tip "Podpowiedź 2"

    Funkcja `c` niczego nie zwraca, ale zmienia tablicę `koszyk`. Co to znaczy
    dla klasyfikacji?

??? tip "Podpowiedź 3"

    W `f` zamień `console.log(x + y)` na `return x + y`. Wypisywanie zostaje
    tam, gdzie funkcję wywołujesz.

### :material-console: Ćwiczenie 5 — zasięg

W `js/zasieg.js` są cztery krótkie programy A–D. **Najpierw przewiduj** wynik
każdego i zapisz go w karcie, **potem** odśwież stronę i zapisz wynik
rzeczywisty. Tam, gdzie wynik jest błędem, napisz, czemu wystąpił.

??? tip "Podpowiedź 1"

    Przy każdym programie zapytaj: w jakim bloku zadeklarowano zmienną
    i czy wiersz, który ją odczytuje, jest w tym samym bloku?

??? tip "Podpowiedź 2"

    Operator `typeof` dla nieistniejącej zmiennej nie zgłasza błędu, tylko
    zwraca napis `"undefined"`.

??? tip "Podpowiedź 3"

    Program D przekazuje do funkcji **kopię** liczby, więc zmiana parametru
    nie zmienia zmiennej na zewnątrz.

### :material-console: Ćwiczenie 6 — rozbij monolit :material-plus-circle: **rozszerzenie**

W `js/monolit.js` cała obsługa zlecenia jest w jednej funkcji. Najpierw
**skopiuj wynik z konsoli**. Potem podziel kod na funkcje, z których każda robi
jedną rzecz: sprawdzenie danych, suma, liczba rowerów, rabat, dopłata
i wydruk. Wynik w konsoli ma być **identyczny**. W karcie wpisz listę nazw
funkcji i zrób zrzut konsoli.

??? tip "Podpowiedź 1"

    Zacznij od fragmentów, które łatwo wydzielić: pętla licząca sumę
    (`sumaNetto`) i wydruk (`drukujParagon`).

??? tip "Podpowiedź 2"

    Funkcje liczące mają **zwracać** wynik. Wywołujący zapisuje go w stałej:
    `const netto = sumaNetto(uslugi);`.

??? tip "Podpowiedź 3"

    Sprawdzenie danych zwraca `true` albo `false`, a `obsluzZlecenie` przerywa
    działanie przez `return`, gdy dostanie `false`. Rabat i dopłatę zapisz jako
    dwie osobne funkcje, żeby osobno je testować.

### :material-console: Ćwiczenie 7 — projekt przed kodem :material-plus-circle: **rozszerzenie**

Opis aplikacji:

> „Karta serwisowa roweru”: mechanik wpisuje dane roweru (numer, marka),
> listę wykonanych czynności z czasem w minutach i cenami części. Program
> sprawdza, czy dane są kompletne, liczy koszt robocizny (stawka za godzinę,
> każda rozpoczęta godzina), sumę za części i łączną kwotę oraz wypisuje kartę.

**Bez pisania kodu** zaproponuj listę funkcji: dla każdej nazwę, parametry
i wynik (tabelka z sekcji 4). Uzasadnij w karcie podział: które funkcje
są procedurami, a które liczą, i dlaczego.

??? tip "Podpowiedź 1"

    Wypisz czasowniki z opisu: sprawdza, liczy, wypisuje. Każde może być
    osobną funkcją.

??? tip "Podpowiedź 2"

    „Każda rozpoczęta godzina” to znajomy wzór z poprzedniego tematu:
    zaokrąglenie w górę.

??? tip "Podpowiedź 3"

    Przykład: `kompletneDane(rower, czynnosci)` → `true/false`;
    `kosztRobocizny(minuty, stawka)` → zł; `sumaCzesci(czynnosci)` → zł;
    `drukujKarte(rower, kwoty)` → nic (procedura).

### :material-console: Ćwiczenie 8 — problematyczny podział :material-star: **dopełnienie**

Dwa podziały tego samego programu wyceny zlecenia:

| Podział A | Podział B |
| --- | --- |
| `wczytaj()` — pobiera dane, sprawdza je i liczy sumę | `daneSaPoprawne(uslugi)` |
| `przetworz()` — liczy rabat, dopłatę i kwotę końcową | `sumaNetto(uslugi)` |
| `wypisz()` — drukuje paragon | `rabatIlosciowy(netto, rowery)` |
| | `doplataEkspres(ekspres)` |
| | `drukujParagon(…)` |

Wybierz w karcie lepszy podział i wskaż co najmniej **dwie wady** drugiego,
odwołując się do czterech cech z sekcji 4.

??? tip "Podpowiedź 1"

    Spróbuj opisać każdą funkcję jednym zdaniem bez słowa „i”.

??? tip "Podpowiedź 2"

    Jak przetestujesz samo liczenie rabatu w podziale A? A w B?

??? tip "Podpowiedź 3"

    Wady A: nazwy nic nie mówią (`przetworz`), funkcje robią wiele zadań
    naraz, rabat da się sprawdzić tylko razem z resztą programu.

---

## Sprawdź się

Test z natychmiastową odpowiedzią. **Nie jest oceniany i nic nie wysyła.**

<div class="quiz" markdown="0">
<script type="application/json">
[
 {
  "pytanie": "Który zestaw wymienia trzy podstawowe konstrukcje programowania strukturalnego?",
  "opcje": ["zmienna, stała, typ", "sekwencja, warunek, pętla", "funkcja, obiekt, tablica", "kompilacja, linkowanie, uruchomienie"],
  "poprawna": 1,
  "wyjasnienie": "Każdy program strukturalny składa się z sekwencji (instrukcje po kolei), warunków (wybór ścieżki) i pętli (powtarzanie). Funkcje służą do porządkowania tych konstrukcji."
 },
 {
  "pytanie": "Ile razy wypisze się napis w poniższym kodzie?",
  "kod": "let n = 10;\nwhile (n > 3) {\n  console.log(\"obieg\");\n  n -= 4;\n}",
  "opcje": ["2", "3", "4", "Nieskończenie wiele razy"],
  "poprawna": 0,
  "wyjasnienie": "Zmienna n przyjmuje kolejno 10, 6 i 2. Warunek n > 3 jest prawdziwy dla 10 i 6, więc ciało pętli wykona się 2 razy; dla 2 warunek jest już fałszywy."
 },
 {
  "pytanie": "Co zwróci wywołanie funkcji, która nie zawiera instrukcji return?",
  "kod": "function podwoj(x) {\n  x * 2;\n}\nconsole.log(podwoj(4));",
  "opcje": ["8", "0", "null", "undefined"],
  "poprawna": 3,
  "wyjasnienie": "Funkcja bez return zwraca wartość undefined. Wyrażenie x * 2 zostaje policzone, ale nikt nie dostaje wyniku."
 },
 {
  "pytanie": "Czym w JavaScripcie różni się procedura od funkcji?",
  "opcje": ["Procedura jest szybsza od funkcji", "Procedura nie może mieć parametrów", "JavaScript nie pozwala pisać procedur", "Procedura robi coś i nie zwraca wyniku; funkcja oblicza i zwraca wartość — oba zapisujesz słowem function"],
  "poprawna": 3,
  "wyjasnienie": "To różnica w roli, nie w składni: oba zapisujesz jako function. Funkcja, która coś liczy, powinna wynik zwracać, a nie wypisywać."
 },
 {
  "pytanie": "Co się stanie po uruchomieniu poniższego kodu?",
  "kod": "function brutto(netto) {\n  const wynik = netto * 1.23;\n  return wynik;\n}\nbrutto(100);\nconsole.log(wynik);",
  "opcje": ["Wypisze 123", "Wypisze undefined", "Zgłosi ReferenceError: wynik is not defined", "Zgłosi SyntaxError"],
  "poprawna": 2,
  "wyjasnienie": "Stała wynik istnieje tylko wewnątrz funkcji. Odwołanie do niej na zewnątrz to błąd wykonania ReferenceError."
 },
 {
  "pytanie": "Który opis funkcji sugeruje, że należy ją podzielić na dwie?",
  "opcje": ["Zwraca kwotę rabatu", "Sprawdza, czy zlecenie jest kompletne", "Liczy rabat i drukuje paragon", "Zamienia minuty na godziny"],
  "poprawna": 2,
  "wyjasnienie": "Gdy opisując funkcję, musisz użyć „i”, to zwykle ma ona dwa zadania: liczenie (funkcja) i wypisywanie (procedura). Pozostałe opisy mówią o jednym zadaniu."
 },
 {
  "pytanie": "Co wypisze poniższy kod?",
  "kod": "const cena = 100;\nfunction podwoj(cena) {\n  cena = cena * 2;\n  return cena;\n}\nconsole.log(podwoj(cena), cena);",
  "opcje": ["200 100", "100 100", "200 200", "100 200"],
  "poprawna": 0,
  "wyjasnienie": "Parametr cena wewnątrz funkcji to osobna zmienna z kopią wartości 100. Funkcja zwraca 200, a zmienna cena na zewnątrz zostaje równa 100."
 },
 {
  "pytanie": "Dlaczego w łańcuchu if / else if warunek „od 200 zł” zapisuje się przed warunkiem „od 100 zł”?",
  "opcje": ["Bo JavaScript wymaga malejących liczb", "Bo wykonuje się pierwsza gałąź z prawdziwym warunkiem, więc 250 zł musi trafić do progu 200, a nie 100", "Bo else if nie działa dla liczb mniejszych niż 200", "Kolejność nie ma znaczenia"],
  "poprawna": 1,
  "wyjasnienie": "Warunki sprawdzane są od góry i wykonuje się tylko pierwsza prawdziwa gałąź. Gdyby próg 100 stał wyżej, kwota 250 zł dostałaby niższą zniżkę."
 }
]
</script>
</div>

---

## Karta pracy

Z tego tematu oddajesz **kartę pracy** oraz **spakowany katalog `struktura`**
z poprawionymi plikami `znizki.js`, `funkcje.js`, `klasyfikacja.js`
i `monolit.js`. Kartę wypełniaj w trakcie ćwiczeń — pyta o rozpoznane
konstrukcje, przewidziane wyniki i projekt funkcji.

<div class="kp-podsumowanie" data-karta="struktura-programu"></div>

<span id="karta" class="kp-kotwica"></span>

???+ karta "Rozwiń kartę pracy"

    !!! info "Twoje odpowiedzi zostają na twoim komputerze"

        Formularz niczego nie wysyła. Plik Worda powstaje dopiero po kliknięciu
        przycisku. Wyczyszczenie danych przeglądania usunie odpowiedzi — kiedy
        skończysz, pobierz plik.

    <div class="karta-pracy" data-karta="struktura-programu"></div>

### Jak ją oddać

1. Katalog `C:\xampp\htdocs\struktura` spakuj do `4TI_<numer w dzienniku>_struktura.zip`.
2. Pobierz kartę pracy przyciskiem pod formularzem.
3. Oba pliki dołącz w **Dzienniku VULCAN → Zadania domowe**, w zadaniu
   *Projektowanie struktury programu — karta pracy*.

---

Poprzedni temat: [Etapy tworzenia programu komputerowego](etapy-tworzenia-programu.md).

Następny temat: *Algorytmy w postaci schematów blokowych i list kroków* (w przygotowaniu).
Zobaczysz w nim, jak ten sam algorytm zapisać rysunkiem i listą kroków.

!!! info "Materiały uzupełniające"

    - Funkcje w JavaScripcie (po polsku): [developer.mozilla.org/pl/docs/Web/JavaScript/Guide/Functions](https://developer.mozilla.org/pl/docs/Web/JavaScript/Guide/Functions)
    - Pętle i iteracje w JavaScripcie (po polsku): [developer.mozilla.org/pl/docs/Web/JavaScript/Guide/Loops_and_iteration](https://developer.mozilla.org/pl/docs/Web/JavaScript/Guide/Loops_and_iteration)
    - Zasięg zmiennych — słowniczek MDN (po angielsku): [developer.mozilla.org/en-US/docs/Glossary/Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
