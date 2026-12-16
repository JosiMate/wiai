# Etapy tworzenia programu komputerowego

!!! abstract "O tym temacie"

    **3 godziny lekcyjne** · Dział IV. Algorytmy i struktura programu
    · efekt kształcenia **INF.03.5.1**

    Klient mówi: „zróbcie mi liczenie rabatu”. Jeśli usiądziesz od razu do
    kodu, napiszesz coś, co działa — tylko niekoniecznie to, o co chodziło.
    Dlatego programy powstają **etapami**: najpierw ustalasz, co ma robić,
    potem jak, dopiero potem piszesz kod, sprawdzasz go i oddajesz klientowi.
    Każdy etap zostawia po sobie **produkt**, na którym opiera się następny.

    W tym temacie przechodzisz cały cykl na małych zleceniach dla serwisu
    „Szprycha” — od analizy opisu słownego po testy przypadków brzegowych.
    W następnych tematach działu rozbudujesz etap „projekt”: strukturę
    programu i schematy blokowe.

    ??? abstract "Plan trzech lekcji"

        | Lekcja | Sekcje | Ćwiczenia |
        | :---: | --- | --- |
        | 1 | 1–2: po co etapy, analiza problemu i specyfikacja | 1–2 |
        | 2 | 3–5: projekt, kodowanie, testowanie (przypadki typowe i brzegowe) | 3–5 |
        | 3 | 6–8: wdrożenie, konserwacja, zmiana wymagań, najczęstsze błędy | 6–7, quiz |

??? rozgrzewka "Na rozgrzewkę — 3 minuty, bez zaglądania"

    Odpowiedz w zeszycie, zanim zaczniesz nowy temat. Odpowiedzi rozwiń
    dopiero wtedy, gdy wszyscy skończą — nie liczą się do oceny.

    1. **Z poprzedniego tematu (Operatory).** Co wypisze w JavaScripcie
       `17 / 5`, a co `17 % 5`?
    2. **Sprzed kilku tygodni (Środowisko).** Który błąd — składni, wykonania
       czy logiczny — interpreter JavaScriptu zgłosi dopiero w trakcie
       działania programu?
    3. **Z dawniejszych tematów (Dział II).** Który znacznik HTML5 opakowuje
       niezależną treść, na przykład wpis na blogu?

    ??? success "Odpowiedzi"

        1. `3.4` i `2`. Operator `/` w JavaScripcie dzieli zawsze z częścią
           ułamkową, a `%` zwraca resztę z dzielenia.
        2. Błąd **wykonania** (np. odwołanie do zmiennej, której nie ma).
           Błąd składni wychodzi, zanim program ruszy, a błąd logiczny nie
           daje żadnego komunikatu — program działa, tylko źle.
        3. `<article>`.

!!! success "Kryteria sukcesu — sprawdź się na koniec tematu"

    Po tym temacie:

    1. Wymienię etapy tworzenia programu we właściwej kolejności i powiem, co jest produktem każdego z nich.
    2. Z opisu słownego wypiszę dane wejściowe, wynik i warunki poprawności.
    3. Ułożę tabelę testów z przypadkami typowymi i brzegowymi i wykonam ją na gotowej funkcji.
    4. Wskażę, na którym etapie powstał błąd i jakiego jest rodzaju.
    5. Napiszę małą funkcję w kolejności: specyfikacja, testy, kod.
    6. Powiem, które etapy trzeba powtórzyć, gdy klient zmieni wymagania.
    7. Ocenię plan projektu i uzasadnię, który zawiedzie wcześniej.

---

## 1. Po co etapy

Program rzadko jest dziełem jednej osoby w jeden wieczór. Ktoś zamawia,
ktoś projektuje, ktoś pisze, ktoś sprawdza, ktoś utrzymuje. Nawet gdy robisz
wszystko sam, te czynności istnieją — pytanie, czy je **zauważasz**, czy
robisz na ślepo.

Typowy podział na etapy:

| Etap | Pytanie, na które odpowiada | Produkt |
| :---: | --- | --- |
| 1. Analiza | Co program ma robić i czego nie ma robić? | specyfikacja (opis wymagań) |
| 2. Projekt | Jak to zbudować: z jakich części, w jakim porządku kroków? | schemat algorytmu, podział na funkcje |
| 3. Kodowanie | Jak to zapisać w wybranym języku? | kod źródłowy |
| 4. Testowanie | Czy działa zgodnie ze specyfikacją? | tabela i raport z testów |
| 5. Wdrożenie | Jak oddać program użytkownikowi? | działająca aplikacja u klienta, instrukcja |
| 6. Konserwacja | Co poprawić i dodać po oddaniu? | poprawki i nowe wersje |

Nazwy etapów bywają różne (kodowanie to też *implementacja*, konserwacja to
*utrzymanie*), ale kolejność myślenia jest ta sama. **Im wcześniej powstał
błąd, tym później zwykle go zobaczysz — i tym więcej pracy trzeba cofnąć.**
Źle zrozumiane wymaganie nie wyjdzie na jaw w edytorze: kod będzie się
kompilował, interpreter niczego nie zgłosi, a wynik i tak będzie zły.

!!! quote "Zasada, którą warto zapamiętać"

    Etap możesz **powtórzyć**, ale nie możesz go **pominąć** bez skutków.
    Pominięta analiza wraca jako błąd w testach, pominięte testy — jako
    reklamacja klienta.

---

## 2. Analiza problemu — dane, wynik, warunki poprawności

Analiza zamienia opis słowny („zróbcie liczenie rabatu”) na **specyfikację**.
Każdy problem programistyczny opisujesz trzema rzeczami:

- **dane wejściowe** — co program dostaje (jakiego typu, z jakiego zakresu),
- **wynik** — co ma zwrócić albo wypisać i w jakiej postaci,
- **warunki poprawności** — kiedy dane są poprawne i co jest poprawnym
  wynikiem (zakresy, zależności, co robić z danymi błędnymi).

Przykład. Opis od kierownika wypożyczalni:

> Wypożyczenie roweru kosztuje 12 zł za pierwszą godzinę i 8 zł za każdą
> kolejną rozpoczętą godzinę, ale nie więcej niż 50 zł. Czas podaje pracownik
> w minutach.

| Element | Zapis |
| --- | --- |
| Dane wejściowe | `minuty` — liczba całkowita |
| Wynik | kwota w złotych — liczba całkowita |
| Warunki poprawności | `minuty` > 0; wynik nie jest mniejszy niż 12 zł i nie większy niż 50 zł; 61 minut to już dwie godziny |

Zauważ, czego opis **nie** mówi: co z czasem dłuższym niż doba, co z czasem
0 minut. To są **pytania do klienta**, a nie rzeczy do zgadywania w kodzie.
Dobra analiza kończy się nie tylko specyfikacją, ale też listą takich pytań.

**Specyfikacja w pięciu zdaniach** — zmieść w nich: do czego służy program,
co dostaje, co zwraca, jakie dane odrzuca, jakie ma ograniczenia.

!!! example "Przewiduj"

    Pracownik wpisał 61 minut. Ile zapłaci klient według powyższego opisu?
    A ile 600 minut?

    ??? success "Przewiduj, potem sprawdź wynik"

        **20 zł** i **50 zł**. 61 minut to dwie rozpoczęte godziny:
        12 + 8 = 20 zł. 600 minut to 10 godzin, czyli 12 + 9 · 8 = 84 zł,
        ale obowiązuje górna granica 50 zł.

---

## 3. Projekt

Projekt odpowiada na pytanie *jak*, zanim napiszesz pierwszy wiersz kodu.
Na tym poziomie decydujesz:

- jakie **kroki** ma wykonać program i w jakiej kolejności,
- na jakie **części** podzielisz program (funkcje, pliki),
- jakie **dane** trzeba przechowywać i w jakich typach.

Dla wypożyczalni projekt może być prostą listą kroków:

1. Zamień minuty na godziny, zaokrąglając **w górę**.
2. Policz kwotę: 12 zł plus 8 zł za każdą godzinę po pierwszej.
3. Jeśli kwota przekracza 50 zł, ustaw 50 zł.
4. Zwróć kwotę.

Jak zapisywać algorytmy w postaci list kroków i schematów blokowych, a jak
dzielić program na funkcje — to tematy kolejnych lekcji działu. Tu zapamiętaj
tylko: **kod powstaje z projektu, nie z głowy w trakcie pisania.**

---

## 4. Kodowanie

Kodowanie to zapis projektu w wybranym języku. W tym dziale jest nim
JavaScript. Projekt z poprzedniej sekcji to kilka wierszy:

```js
function koszt(minuty) {
  const godziny = Math.ceil(minuty / 60);   // zaokrąglenie w górę
  const kwota = 12 + (godziny - 1) * 8;
  return Math.min(kwota, 50);               // górna granica
}
```

Każdy wiersz odpowiada krokowi z projektu. Gdy w kodzie robisz coś, czego nie
ma w projekcie, to znak, że projekt był niepełny — wróć i uzupełnij go.

!!! example "Przewiduj"

    Co zwróci `koszt(0)`? Czy specyfikacja dopuszcza taką daną?

    ??? success "Przewiduj, potem sprawdź wynik"

        Zwróci **4**. `Math.ceil(0 / 60)` to 0 godzin, więc kwota to
        12 + (0 − 1) · 8 = 4. Specyfikacja mówi jednak, że `minuty` > 0,
        więc taka dana jest błędna — a funkcja milczy i zwraca bezsensowny
        wynik. Brakuje obsługi danych błędnych, którą trzeba było
        przewidzieć w analizie i projekcie.

---

## 5. Testowanie

Testowanie sprawdza **zgodność ze specyfikacją**. Przy teście wynik
oczekiwany wyznaczasz ze specyfikacji, **zanim** uruchomisz program — inaczej
sprawdzasz, czy kod zgadza się sam ze sobą.

### Rodzaje błędów i kto je znajdzie

Z tematu o środowisku znasz trzy rodzaje błędów. Testowanie jest jedynym
etapem, na którym wyjdzie na jaw trzeci:

| Rodzaj | Kto zgłasza | Przykład w JavaScripcie |
| --- | --- | --- |
| składni | interpreter, przed uruchomieniem pliku | brakujący nawias |
| wykonania | interpreter, w trakcie działania | `ReferenceError: rowrey is not defined` — literówka w nazwie zmiennej |
| logiczny | **nikt** — program działa, ale liczy źle | `kwota > 5` zamiast `kwota >= 5` |

### Przypadki typowe i brzegowe

Dobry zestaw testów zawiera:

- **przypadki typowe** — zwykłe dane ze środka zakresu,
- **przypadki brzegowe** — wartości tuż przy granicy warunku (poniżej,
  równo na granicy, powyżej) i skrajne (zero, wartość największa),
- **dane błędne** — takie, które specyfikacja każe odrzucić.

Dla `koszt(minuty)` granice to 60 i 61 minut (zmiana liczby godzin) oraz
okolice 50 zł:

| `minuty` | Rodzaj testu | Oczekiwany wynik |
| :---: | --- | :---: |
| 30 | typowy | 12 |
| 60 | brzegowy: dokładnie godzina | 12 |
| 61 | brzegowy: tuż po granicy | 20 |
| 600 | brzegowy: górny limit ceny | 50 |
| 0 | dana błędna | odrzucić |

Błędy najczęściej siedzą **przy granicach** — tam, gdzie programista musiał
zdecydować między `>` a `>=`.

!!! example "Przewiduj"

    Ktoś napisał warunek rabatu tak: `if (staly && kwota > 200)`, a specyfikacja
    mówi: „co najmniej 200 zł”. Ile da `rabat(200, true)` przy rabacie 10%,
    a ile `rabat(201, true)`?

    ??? success "Przewiduj, potem sprawdź wynik"

        `rabat(200, true)` daje **200** — rabatu nie ma, a powinno być 180.
        `rabat(201, true)` daje **180.9** — tu rabat jest. Błąd widać tylko
        dla wartości **dokładnie na granicy**. Test z kwotą 300 niczego by
        nie wykrył.

---

## 6. Wdrożenie i konserwacja

**Wdrożenie** to oddanie programu użytkownikowi: instalacja albo publikacja
na serwerze, konfiguracja, instrukcja, szkolenie. Dla aplikacji internetowej
oznacza to przeniesienie plików z komputera programisty na serwer
produkcyjny (pamiętasz różnicę wersji PHP między XAMPP-em a hostingiem?).

**Konserwacja** trwa najdłużej i obejmuje trzy rodzaje prac:

- **poprawki błędów** znalezionych przez użytkowników,
- **zmiany** wynikające z nowych przepisów albo wymagań klienta,
- **dostosowanie** do nowych wersji środowiska (przeglądarki, PHP, bazy).

Dobrze zrobione wcześniejsze etapy — czytelna specyfikacja i tabela testów —
są tu najcenniejsze: po zmianie uruchamiasz te same testy i widzisz, czy
nic się nie zepsuło.

---

## 7. Cykl się powtarza — zmiana wymagań

Etapy nie biegną raz, w jedną stronę. Klient zmienia zdanie, test wykazuje
brak w specyfikacji, użytkownik zgłasza błąd. Wtedy **cofasz się do etapu,
w którym zmiana powstaje, i przechodzisz kolejne jeszcze raz**.

Przykład: serwis dodaje wymaganie „stały klient ma 10% rabatu niezależnie od
liczby rowerów, rabaty się nie sumują”. Zmieniasz **specyfikację**
(nowa dana wejściowa, nowy warunek), potem **projekt** (gdzie sprawdzić, który
rabat większy), potem **kod**, **testy** (nowe przypadki brzegowe: 5 rowerów
i stały klient) i **wdrożenie**. Jeśli zaczniesz od kodu, nie będziesz wiedzieć,
co dokładnie zmieniłeś ani co sprawdzić.

---

## 8. Najczęstsze błędy

| Objaw | Przyczyna | Co zrobić |
| --- | --- | --- |
| Program działa, ale klient mówi, że to nie to | pominięta albo powierzchowna analiza | wróć do specyfikacji, ustal z klientem dane, wynik i warunki; zapisz pytania, które wcześniej pominąłeś |
| Wszystkie testy zdały, a błąd jest | testy tylko typowe, bez brzegowych | dopisz wartości na granicy warunku: poniżej, równo, powyżej |
| Test „zdaje”, bo oczekiwany wynik skopiowany z programu | oczekiwany wynik nie pochodzi ze specyfikacji | wyznacz go ręcznie z opisu, zanim uruchomisz kod |
| Poprawka jednego miejsca psuje inne | brak testów do ponownego uruchomienia | zachowaj tabelę testów i uruchamiaj ją po każdej zmianie |
| `ReferenceError: … is not defined` | literówka w nazwie albo zmienna spoza zasięgu | porównaj nazwę w komunikacie z deklaracją; to błąd kodowania, nie projektu |

---

## Ćwiczenia

Pobierz paczkę i **rozpakuj katalog `etapy` do `C:\xampp\htdocs\`** — ma
powstać `C:\xampp\htdocs\etapy\index.html`. Otwórz ten katalog w VS Code:
**File → Open Folder** (w polskiej wersji: **Plik → Otwórz folder**).
Wyniki ćwiczeń 3–5 zobaczysz w konsoli (**F12**).

[:material-folder-zip: Etapy — paczka startowa (.zip)](../pliki/etapy-start.zip){ .md-button .md-button--primary download="etapy-start.zip" }

Ćwiczenia 1–2 są dla wszystkich, 3–4 także, ćwiczenie 5 jest na ocenę 4,
a 6–7 na oceny 4–5.

### :material-console: Ćwiczenie 1 — kolejność etapów

Na kartce rozetnij albo przepisz sześć nazw etapów w losowej kolejności
i sześć produktów: *raport z testów*, *kod źródłowy*, *specyfikacja*,
*schemat algorytmu*, *poprawki po zgłoszeniach*, *działająca aplikacja
u klienta*. Ułóż etapy w kolejności i do każdego dopasuj produkt. W karcie
pracy zapisz kolejność i dopasowanie.

??? tip "Podpowiedź 1"

    Zacznij od tego, co musi być **pierwsze**: nie da się projektować, nie
    wiedząc, co ma robić program.

??? tip "Podpowiedź 2"

    Produkt etapu to to, co dostaje do ręki **następny** etap. Co dostaje
    programista (kodowanie)? Co dostaje tester?

??? tip "Podpowiedź 3"

    Analiza → specyfikacja; projekt → schemat algorytmu; kodowanie → kod
    źródłowy; testowanie → raport z testów; wdrożenie → działająca aplikacja
    u klienta; konserwacja → poprawki po zgłoszeniach.

### :material-console: Ćwiczenie 2 — analiza zlecenia

Opis od klienta:

> Rower po naprawie czeka w serwisie na odbiór. Można go odebrać przez
> 7 dni bez opłaty; od ósmego dnia naliczamy 5 zł za
> każdy dzień, ale łącznie nie więcej niż 100 zł.

Wypełnij w karcie pracy trzy wiersze: **dane wejściowe**, **wynik**,
**warunki poprawności**. Dopisz, czego opis nie mówi i o co zapytasz klienta.

??? tip "Podpowiedź 1"

    Czy „dzień” to liczba całkowita? Czy może być 0? Ujemna?

??? tip "Podpowiedź 2"

    Przy jakiej liczbie dni opłata osiąga górną granicę 100 zł?

??? tip "Podpowiedź 3"

    Dana: `dni` — liczba całkowita ≥ 0. Wynik: opłata w zł, od 0 do 100.
    Pytania do klienta: czy dzień rozpoczęty liczy się jak cały, co z danymi
    błędnymi (odrzucić czy traktować jak 0).

### :material-console: Ćwiczenie 3 — specyfikacja do testów

W pliku `js/rabat.js` jest gotowa funkcja `rabat(kwota, staly)`; jej
**nie zmieniasz**. Specyfikacja jest w komentarzu. Ułóż w karcie pracy tabelę
sześciu testów (trzy typowe, trzy brzegowe): dane, **oczekiwany** wynik
(z opisu!), **otrzymany** wynik (z konsoli). Dopisz wywołania `sprawdz(…)`
w pliku i uruchom.

??? tip "Podpowiedź 1"

    Granica warunku to 200 zł. Przetestuj wartości poniżej, równo na granicy
    i powyżej, a także klienta stałego i niestałego.

??? tip "Podpowiedź 2"

    Dla klienta niestałego rabatu nie ma nigdy, więc kwota 500 zł niczego
    nie wykaże. Najciekawsze są 199, 200 i 201 dla klienta stałego.

??? tip "Podpowiedź 3"

    `sprawdz(300, true, 270);` `sprawdz(200, true, 180);`
    `sprawdz(199, true, 199);` — drugi test zakończy się komunikatem BŁĄD.
    Wskaż w karcie, w którym wierszu funkcji jest przyczyna.

### :material-console: Ćwiczenie 4 — gdzie jest błąd?

Plik `js/zlecenie.js` liczy cenę zlecenia i ma **trzy usterki**. Naprawiaj je
po kolei, aż wszystkie wiersze pokażą OK. Do każdej usterki zapisz w karcie:
**etap, w którym powstała** (analiza, projekt, kodowanie) oraz **rodzaj**
(składni, wykonania, logiczny).

??? tip "Podpowiedź 1"

    Pierwsza usterka zatrzymuje skrypt komunikatem w konsoli. Przeczytaj
    nazwę zmiennej z komunikatu i znajdź ją w funkcji.

??? tip "Podpowiedź 2"

    Po naprawie pierwszej błędne będą wyniki z trybem ekspresowym.
    Przeczytaj jeszcze raz wymagania w komentarzu: dopłata dotyczy
    **całego zamówienia**, nie jednego roweru.

??? tip "Podpowiedź 3"

    Trzecia ujawnia się przy dokładnie 5 rowerach (405 zł zamiast 450).
    Wymaganie mówi „od 5 rowerów”. Które porównanie to oddaje?

### :material-console: Ćwiczenie 5 — minimalny cykl :material-plus-circle: **rozszerzenie**

W pliku `js/przechowanie.js` jest opis z ćwiczenia 2 i pusta funkcja `oplata`.
Wykonaj cykl **w tej kolejności** i pokaż prowadzącemu po każdym kroku:

1. Zapisz specyfikację (dane, wynik, warunki) — w karcie pracy.
2. Uzupełnij tabelę testów wartościami z opisu (zamiast `"?"`) i dopisz dwa
   własne testy brzegowe.
3. Napisz funkcję tak, żeby wszystkie testy dały OK. Wklej kod do karty.

??? tip "Podpowiedź 1"

    Najpierw policz na kartce: ile wynosi opłata po 7, 8 i 9 dniach?
    A po 27 i 30?

??? tip "Podpowiedź 2"

    Dni płatne to `dni - 7`, ale nie mniej niż 0. Pomocne:
    `Math.max(a, b)`, `Math.min(a, b)`, `Number.isInteger(x)`.

??? tip "Podpowiedź 3"

    Najpierw odrzuć dane błędne (`return null`), potem policz
    `Math.min(Math.max(dni - 7, 0) * 5, 100)`.

### :material-console: Ćwiczenie 6 — zmiana wymagań :material-plus-circle: **rozszerzenie** :material-star: **dopełnienie**

Klient dopisuje: „stały klient ma 10% rabatu niezależnie od liczby rowerów;
jeśli zlecenie kwalifikuje się też do rabatu od 5 rowerów, **stosujemy tylko
jeden, większy rabat**, a rabaty się nie sumują”. Zapisz w karcie:

1. które etapy trzeba powtórzyć i **co zmienia się w każdym z nich**,
2. co się stanie, gdy ktoś zacznie od zmiany kodu, pomijając analizę.

??? tip "Podpowiedź 1"

    Zacznij od specyfikacji: jaka nowa **dana wejściowa** pojawia się
    w funkcji liczącej cenę?

??? tip "Podpowiedź 2"

    Nowe przypadki brzegowe: stały klient i 4 rowery, stały klient i 5 rowerów,
    niestały klient i 5 rowerów. Który rabat jest wtedy większy?

??? tip "Podpowiedź 3"

    Powtarzasz: analizę, projekt, kod, testy i wdrożenie. Bez analizy
    nie wiadomo, czy „większy rabat” znaczy większy procentowo, czy
    w złotych — i tego kod nie rozstrzygnie.

### :material-console: Ćwiczenie 7 — oceń cudzy plan :material-star: **dopełnienie**

Dwa plany projektu „kalkulator wycen dla Szprychy”:

- **Plan A:** analiza z klientem → projekt → kodowanie → wdrożenie. Testów
  nie ma, „bo programista sprawdzi w przeglądarce”.
- **Plan B:** kodowanie → testy → wdrożenie. Analizy i projektu nie ma,
  „bo wymagania są oczywiste”.

Wybierz plan, który **zawiedzie wcześniej**, i uzasadnij w karcie pracy:
w którym momencie zobaczysz skutki i co będzie kosztowało więcej.

??? tip "Podpowiedź 1"

    Pytanie nie brzmi „który plan jest gorszy”, tylko „kiedy pierwszy raz
    coś pójdzie nie tak”.

??? tip "Podpowiedź 2"

    W planie B testy powstają bez specyfikacji. Z czego wyznaczysz wyniki
    oczekiwane?

??? tip "Podpowiedź 3"

    W planie A błędy zostaną w programie i wyjdą u klienta. W planie B nie
    ma punktu odniesienia już na etapie testów. Uzasadnij wybór jednym
    konkretnym przykładem, np. granicą rabatu 5 rowerów.

---

## Sprawdź się

Test z natychmiastową odpowiedzią. **Nie jest oceniany i nic nie wysyła.**

<div class="quiz" markdown="0">
<script type="application/json">
[
 {
  "pytanie": "Który zapis przedstawia właściwą kolejność etapów tworzenia programu?",
  "opcje": ["kodowanie → analiza → projekt → testowanie → wdrożenie", "analiza → projekt → kodowanie → testowanie → wdrożenie", "projekt → analiza → testowanie → kodowanie → wdrożenie", "analiza → kodowanie → projekt → wdrożenie → testowanie"],
  "poprawna": 1,
  "wyjasnienie": "Najpierw ustalasz, co program ma robić (analiza), potem jak (projekt), potem piszesz kod, sprawdzasz go i dopiero wdrażasz. Po wdrożeniu zaczyna się konserwacja."
 },
 {
  "pytanie": "Co jest produktem etapu analizy?",
  "opcje": ["Kod źródłowy", "Raport z testów", "Specyfikacja: dane wejściowe, wynik i warunki poprawności", "Instrukcja dla użytkownika"],
  "poprawna": 2,
  "wyjasnienie": "Analiza kończy się opisem wymagań. Na nim opiera się projekt, a wyniki oczekiwane w testach wyznacza się właśnie ze specyfikacji."
 },
 {
  "pytanie": "Funkcja liczy rabat, ale dla kwoty dokładnie 200 zł zwraca kwotę bez rabatu, choć specyfikacja mówi „od 200 zł”. Co ten błąd wykryje?",
  "opcje": ["Interpreter, przed uruchomieniem pliku", "Interpreter, w trakcie działania programu", "Nic — to nie jest błąd", "Test z przypadkiem brzegowym"],
  "poprawna": 3,
  "wyjasnienie": "To błąd logiczny: program działa i nie zgłasza komunikatu. Wykryje go dopiero test z wartością dokładnie na granicy."
 },
 {
  "pytanie": "Który zestaw testów dla warunku „rabat od 5 rowerów” zawiera przypadki brzegowe?",
  "opcje": ["4, 5 i 6 rowerów", "10, 20 i 30 rowerów", "1, 2 i 3 rowery", "Dowolne trzy liczby"],
  "poprawna": 0,
  "wyjasnienie": "Przypadek brzegowy leży przy granicy warunku: tuż pod nią (4), dokładnie na niej (5) i tuż nad nią (6). Pozostałe zestawy są od granicy daleko."
 },
 {
  "pytanie": "W którym etapie najtaniej poprawić błąd w wymaganiu?",
  "opcje": ["W analizie, zanim powstanie projekt i kod", "W kodowaniu", "Po wdrożeniu, gdy zgłosi go klient", "Wszędzie tak samo"],
  "poprawna": 0,
  "wyjasnienie": "Im wcześniej powstał błąd, tym więcej etapów trzeba powtórzyć, gdy wyjdzie na jaw późno. Błąd w specyfikacji poprawiony od razu nie zmienia jeszcze ani projektu, ani kodu."
 },
 {
  "pytanie": "Specyfikacja mówi: „minuty > 0, wynik od 12 do 50 zł”. Co oznacza zapis „minuty > 0” w tej specyfikacji?",
  "kod": "function koszt(minuty) {\n  const godziny = Math.ceil(minuty / 60);\n  return Math.min(12 + (godziny - 1) * 8, 50);\n}",
  "opcje": ["Wynik funkcji musi być dodatni", "Warunek poprawności danych wejściowych", "Wymaganie dotyczące wyglądu strony", "Opis błędu składni"],
  "poprawna": 1,
  "wyjasnienie": "Warunek poprawności mówi, jakie dane program przyjmuje. Dla 0 minut funkcja zwróci 4 zł, czyli wartość spoza dopuszczalnego zakresu 12–50 — dlatego dane błędne trzeba odrzucić."
 },
 {
  "pytanie": "Kod odwołuje się do nieistniejącej zmiennej `rowrey` zamiast `rowery`. Jakiego rodzaju to błąd i na jakim etapie powstał?",
  "opcje": ["Błąd składni; analiza", "Błąd wykonania; kodowanie", "Błąd logiczny; projekt", "Błąd wykonania; wdrożenie"],
  "poprawna": 1,
  "wyjasnienie": "Interpreter zgłosi ReferenceError dopiero w trakcie działania (błąd wykonania), a przyczyną jest literówka przy pisaniu kodu — etap kodowania."
 },
 {
  "pytanie": "Po zmianie wymagań przez klienta, w jakiej kolejności zaczynasz zmiany?",
  "opcje": ["Od kodu, bo to on jest zmieniany", "Od testów, bo kod już istnieje", "Od specyfikacji, a potem projekt, kod, testy i wdrożenie", "Od wdrożenia, żeby klient szybciej zobaczył efekt"],
  "poprawna": 2,
  "wyjasnienie": "Wracasz do etapu, w którym zmiana powstaje (specyfikacja), i przechodzisz kolejne etapy jeszcze raz. Start od kodu zostawia specyfikację i testy nieaktualne."
 }
]
</script>
</div>

---

## Karta pracy

Z tego tematu oddajesz **kartę pracy** oraz **spakowany katalog `etapy`**
z uzupełnionym plikiem `js/przechowanie.js`. Kartę wypełniaj w trakcie
ćwiczeń — pyta o tabelę testów, usterki i zmiany wymagań.

<div class="kp-podsumowanie" data-karta="etapy-tworzenia-programu"></div>

<span id="karta" class="kp-kotwica"></span>

???+ karta "Rozwiń kartę pracy"

    !!! info "Twoje odpowiedzi zostają na twoim komputerze"

        Formularz niczego nie wysyła. Plik Worda powstaje dopiero po kliknięciu
        przycisku. Wyczyszczenie danych przeglądania usunie odpowiedzi — kiedy
        skończysz, pobierz plik.

    <div class="karta-pracy" data-karta="etapy-tworzenia-programu"></div>

### Jak ją oddać

1. Katalog `C:\xampp\htdocs\etapy` spakuj do `4TI_<numer w dzienniku>_etapy.zip`.
2. Pobierz kartę pracy przyciskiem pod formularzem.
3. Oba pliki dołącz w **Dzienniku VULCAN → Zadania domowe**, w zadaniu
   *Etapy tworzenia programu komputerowego — karta pracy*.

---

Poprzedni temat: [Operatory arytmetyczne, bitowe, logiczne oraz relacji](../dzial-3/operatory.md).

Następny temat: [Projektowanie struktury programu – instrukcje, procedury, funkcje](struktura-programu.md).
Zobaczysz w nim, jak podzielić projekt z tego tematu na funkcje.

!!! info "Materiały uzupełniające"

    - Instrukcje warunkowe i pętle w JavaScripcie (po polsku): [developer.mozilla.org/pl/docs/Web/JavaScript/Guide/Control_flow_and_error_handling](https://developer.mozilla.org/pl/docs/Web/JavaScript/Guide/Control_flow_and_error_handling)
    - `Math.ceil()` w JavaScripcie (po polsku): [developer.mozilla.org/pl/docs/Web/JavaScript/Reference/Global_Objects/Math/ceil](https://developer.mozilla.org/pl/docs/Web/JavaScript/Reference/Global_Objects/Math/ceil)
