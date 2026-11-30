# Program `energy`: prąd domu, kempingu i lokatora

Legenda: „lub” znaczy co najmniej 1 z członów. „Albo” znaczy dokładnie 1 z członów. MUSI to wymóg. NIE WOLNO to zakaz. MOŻE to zezwolenie.

Każda liczba w przykładach wyjścia jest wartością przykładową. Program wypisuje w tych miejscach wartości z danych.

## Słownik

| Termin | Definicja | Nie pisz |
|---|---|---|
| licznik | Licznik Energa w taryfie G12w, który mierzy cały obiekt. | „główny”, „zakład” |
| SUPLA | Podlicznik SUPLA, który mierzy kemping razem ze szkutnikiem. | „podlicznik” bez nazwy |
| doba | Okres od 00:00 do 24:00 czasu lokalnego (23 h albo 25 h w dniu zmiany czasu). | „dzień” jako 24 h |
| pełna doba | Doba, w której licznik zgłasza komplet danych i SUPLA pominęła co najwyżej 30 min. | „kompletna” bez warunku |
| okres z gośćmi | Okres od dnia startu sezonu do dnia, w którym końcowy gość wyjechał (bez tego dnia). | „sezon” bez dat |
| stan | Katalog z plikami danych programu, domyślnie `~/.local/state/energy`. | „cache” |

## 1. Cel programu i pozycje

Program `energy` liczy zużycie prądu w kWh i koszt w zł dla 4 pozycji. Program prognozuje zużycie na 7 dób i na 30 dób. Program pokazuje odchylenia rzeczywistości od prognozy.

| Pozycja | Definicja |
|---|---|
| `all` | Licznik: dom, kemping i szkutnik razem. |
| `house` | Dom: licznik minus SUPLA, osobno w strefie 1 i w strefie 2. |
| `camp` | Kemping: SUPLA, czyli kemping razem ze szkutnikiem. |
| `szkutnik` | Lokator. Poza okresem z gośćmi szkutnik = `camp`. W okresie z gośćmi program liczy szkutnika z odczytów jego licznika analogowego. |

Sezon opisują 2 listy dat w pliku `season.json`: daty startu i daty wyjazdu końcowego gościa. Jeżeli plik nie ma dat, to program liczy szkutnika tylko z odczytów.

## 2. Źródła danych i pliki stanu

| Plik w stanie | Zawartość | Kto zapisuje | Częstość zapisu |
|---|---|---|---|
| `daily.json` | Doby licznika: kWh w strefie 1, kWh w strefie 2, znacznik kompletu. | `energy fetch` (Mój Licznik) | co 1 h; pełne 400 dób co 24 h |
| `camp.json` | Doby SUPLA: kWh w strefach i minuty z pomiarem. | `energy fetch` (SUPLA Cloud) | co 1 h; pełne 400 dób co 24 h |
| `temps.json` | Średnie temperatury dób, `next3` dla bloku `forecast3`, nazwa modelu pogody. | `energy fetch` (Open-Meteo) | co 1 h; archiwum 5 lat co 24 h |
| `forecasts.jsonl` | Prognozy dobowe na 30 dób dla każdej pozycji. | `energy fetch` | 1 wpis na pozycję na dobę |
| `backtest.json` | Wynik backtestu: metody, MAE, pasma. | `energy fetch`, `energy backtest` | 1 raz na dobę |
| `szkutnik.json` | Odczyty licznika szkutnika: czas i kWh. | `energy reading` | przy każdym zdjęciu licznika |
| `season.json` | Daty startu sezonu i daty wyjazdu końcowego gościa. | `energy season` | przy każdej zmianie sezonu |
| `invoices.json` | Faktury Energa: numer, okres, kWh, kwota. | owner, ręcznie | po każdej fakturze |

Zmienna `ENERGY_STATE` zmienia katalog stanu. Program zapisuje pliki JSON przez plik tymczasowy i zamianę nazwy. Program dopisuje linie do `forecasts.jsonl`.

## 3. Koszt

### Strefy G12w

Strefa 2 obejmuje każdą godzinę dnia wolnego. W dniu roboczym strefa 2 obejmuje godziny 13:00–15:00 i 22:00–06:00. Pozostałe godziny dnia roboczego należą do strefy 1.

Dzień wolny to sobota, niedziela i każde święto ustawowe. Program zna święta stałe, Poniedziałek Wielkanocny i Boże Ciało. Program liczy datę Wielkanocy algorytmem Meeusa.

### Cena 1 kWh

Cena 1 kWh w strefie $z$ jest sumą 3 składników: $P_z = E_z + N_z + \sum_k A_k$

- $P_z$: cena brutto 1 kWh w strefie $z$, zł/kWh;
- $E_z$: cena energii w strefie $z$ (stała `ENERGY`), zł/kWh;
- $N_z$: zmienna stawka sieciowa w strefie $z$ (stała `NETWORK`), zł/kWh;
- $A_k$: opłata jakościowa, OZE i kogeneracyjna (stała `PER_KWH`), zł/kWh.

### Opłaty stałe

Program dzieli opłaty miesięczne licznika na doby miesiąca: $F_d = \frac{\sum_j M_j + C(Y)}{D_m}$

- $F_d$: opłaty stałe doby $d$, zł;
- $M_j$: opłata abonamentowa i stała sieciowa (stała `MONTHLY`), zł/miesiąc;
- $C(Y)$: opłata mocowa według zużycia licznika z 365 dób $Y$, zł/miesiąc;
- $D_m$: liczba dni miesiąca doby $d$.

Każda pozycja dostaje część $F_d$ równą udziałowi pozycji w kWh licznika tej doby. Szkutnik dostaje część według kWh szkutnika.

### Procedura po nowej fakturze albo po zmianie cennika

1. Dopisz fakturę do `invoices.json`: numer, `start`, `end`, `kwh`, `zl`.
2. Uruchom `energy report`.
3. Porównaj kwotę „wyliczenie” z kwotą faktury w końcowej linii raportu.
4. Jeżeli różnica przekracza 0,5 %, to przepisz stawki z faktury do stałych `ENERGY`, `NETWORK`, `PER_KWH` i `MONTHLY`.
5. Uruchom `energy --test` i `energy report` ponownie.

Wynik: końcowa linia raportu pokazuje różnicę co najwyżej 0,5 %.

## 4. Komendy

| Komenda | Działanie |
|---|---|
| `energy fetch` | Pobiera licznik, SUPLA i temperatury. Zapisuje prognozy i backtest. |
| `energy report` | Wypisuje pełny raport w terminalu bez sieci. |
| `energy facts` | Wypisuje wszystkie linie paska bez sieci. |
| `energy bar` | Wypisuje 1 linię paska dopasowaną do 31 znaków. |
| `energy backtest` | Porównuje metody prognozy i zapisuje wynik w `backtest.json`. |
| `energy season start RRRR-MM-DD` | Zapisuje dzień startu sezonu. |
| `energy season end RRRR-MM-DD` | Zapisuje dzień wyjazdu końcowego gościa. |
| `energy reading KWH [RRRR-MM-DD GG:MM]` | Zapisuje 1 odczyt licznika szkutnika. |
| `energy --test` | Uruchamia test offline w katalogu tymczasowym. |

Przykłady wyjścia (linia z `$` to komenda; liczby i daty są przykładowe):

```
$ energy fetch                      # serwis dopisuje do logu po udanym pobraniu:
2026-12-01 10:05:12 fetched
$ energy report                     # fragment
=== DOM ===
  ten tydzień       70.0 kWh  (50% w strefie 2)      70.00 zł
  Metoda prognozy (najmniejsze MAE w `energy backtest`): 1 doba M2, 7 dób M3, 30 dób M3
  Prognoza 7 dni: 90 kWh (80 %: 80–110, 95 %: 75–120), 90 zł (80 %: 80–105, 95 %: 75–115)
$ energy backtest                   # fragment
MAE w kWh        1 doba  suma 7 dób  suma 30 dób
house     M2        2.4         9.0         28.0
          M3        2.5         9.0         27.5
          wybrane: 1 doba M2, 7 dób M3, 30 dób M3
$ energy season end 2026-10-31
guests … – 2026-10-31 (szkutnik = campsite from that day)
$ energy reading 12000.5 2026-12-01 10:00
szkutnik: 4 reading(s), last 12000.5 kWh at 2026-12-01T10:00
$ energy --test                     # fragment
OK   moving holidays are free days
OK   all = house + camp for +7d and +30d
```

Przykład `energy facts` i `energy bar` zawiera rozdział 5.

## 5. Pasek dwm

Blok energii wywołuje `energy bar` co 5 s. Blok pokazuje 1 linię z `energy facts` i zmienia linię co 30 s. Prawy przycisk myszy pokazuje wszystkie linie w powiadomieniu. Kółko myszy nie zmienia linii bloku energii.

Każda linia zaczyna się nazwą pozycji w kolorze. Linia na pasku ma co najwyżej 31 znaków. Dłuższa linia traci najpierw liczbę kWh, a potem koniec.

Każda pozycja ma linie w tej kolejności. Najpierw stoją okresy `today`, `week`, `month` i `year`. Potem stoją wykres 14 pełnych dób, prognoza `+7d` i `+30d` oraz odchylenia `dev`. Przykład `energy facts` dla domu (liczby przykładowe):

```
house today 10.0kWh 8.00zł
house week 70.0kWh 70.0zł
house month 360kWh 350zł
house year 3600kWh 3600zł
house ▁▂▄▆█▆▄▂▁▂▄▆▅▃ 6-14kWh
house +7d 90.0kWh 90.0zł 80-105
house dev1d -3.0kWh -2.0zł -30%
```

Linia `house +7d 89.2kWh 87.2zł 78-104` znaczy:

- prognoza zużycia domu na 7 kolejnych dób wynosi 89,2 kWh;
- prognoza kosztu tych dób wynosi 87,2 zł;
- pasmo 80 % kosztu wynosi od 78 zł do 104 zł włącznie.

Linia `house dev1d -3.4kWh -2.3zł -31%` znaczy:

- zużycie domu w dobie poprzedniej było o 3,4 kWh mniejsze od prognozy;
- koszt doby był o 2,3 zł mniejszy od prognozy;
- różnica wynosi −31 % prognozy.

Liczba w `dev1d` to liczba dób z zapisaną prognozą. Program pokazuje odchylenie 1 doby, 7 dób i 30 dób. Program pomija linię z tą samą liczbą dób co linia przed nią.

Wykres `house ▁▂▄▆█▆▄▂▁▂▄▆▅▃ 6-14kWh` czytaj tak:

- każdy znak to 1 doba; najstarsza doba stoi z lewej strony;
- słupek `▁` to najmniejsze zużycie z 14 dób (6 kWh), słupek `█` to największe (14 kWh);
- spacja to doba bez danych albo doba, która nie jest pełna;
- jeżeli każda doba ma to samo zużycie, to każdy słupek ma wysokość `▄`.

Jeżeli linia wykresu przekracza 31 znaków, to program usuwa jednostkę kWh, a potem najstarsze doby. Jeżeli dane pozycji mają więcej niż 6 h, to linia pokazuje `stale since` i datę pobrania.

## 6. Prognoza

Program porównuje 4 metody:

| Metoda | Prognoza dobowa |
|---|---|
| M1 | Regresja kWh względem stopniodni z 365 dób. |
| M2 | Średnia z 28 dób, osobno dni robocze i dni wolne. |
| M3 | Mediana tego samego dnia tygodnia z 8 tygodni. |
| M4 | M2 z poprawką na temperaturę; nachylenie pochodzi z M1. |

Stopniodni doby z temperaturą średnią $T$ wynoszą: $H = \max(0,\ 15{,}5 - T)$

- $H$: stopniodni doby, °C;
- $T$: średnia temperatura doby, °C.

Metoda M1 prognozuje $k = a + b \cdot H$, gdzie $a$ i $b$ pochodzą z regresji, a $k$ to kWh doby.

Backtest działa tak:

1. Program wybiera każdą dobę $T$ od 28. doby danych.
2. Każda metoda prognozuje doby od $T+1$ do $T+30$ z pełnych dób przed dobą $T$.
3. Program liczy błąd: rzeczywiste kWh minus prognoza kWh.
4. Program liczy MAE dla doby $T+1$, sumy 7 dób i sumy 30 dób.

Program liczy okno 7 dób albo 30 dób tylko wtedy, gdy pierwsza i końcowa doba okna są pełne. Program wybiera dla każdego horyzontu metodę o najmniejszym MAE. Jeżeli horyzont ma mniej niż 30 błędów, to program wybiera M2. Prognoza `all` jest sumą prognozy `house` i prognozy `camp` dla każdej doby.

Dla `camp` i `szkutnik` program uczy metodę na dobach z tego samego okresu: z gośćmi albo bez gości. Jeżeli okres nie ma takich dób, to program używa wszystkich dób.

Pasmo 80 % to przedział od kwantyla 10 % do kwantyla 90 % błędów backtestu. Pasmo 95 % to przedział od kwantyla 2,5 % do kwantyla 97,5 %: $[\,f + q_{0{,}10},\ f + q_{0{,}90}\,]$

- $f$: prognoza sumy 7 dób albo 30 dób, kWh;
- $q_p$: kwantyl $p$ błędów backtestu wybranej metody, kWh.

`energy backtest` podaje też pokrycie poza próbą. To odsetek wyników w paśmie zbudowanym tylko z błędów znanych w dobie prognozy.

Ograniczenia:

- backtest podaje M1 i M4 rzeczywistą temperaturę dób od $T+1$ do $T+15$; MAE tych metod jest zaniżone;
- okna 30 dób nakładają się, więc niezależnych okien jest mniej niż błędów;
- program rozkłada energię z przerwy SUPLA równo na odcinki 10 min, więc doby przerwy nie są pełne.

## 7. Szkutnik

Licznik szkutnika jest licznikiem analogowym za SUPLA. Owner fotografuje licznik i zapisuje odczyt komendą `energy reading`.

W okresie z gośćmi program rozkłada zużycie od odczytu do odczytu równo w czasie. Każda doba dostaje proporcje stref kempingu z tej doby. Poza okresem z gośćmi szkutnik = `camp`. Program nie potrzebuje wtedy odczytów.

Jeżeli przedział od odczytu do odczytu obejmuje dzień wyjazdu końcowego gościa, to program liczy stan licznika o 00:00 tego dnia. Wzór: $R_e = R_b - S(e, t_b)$

- $R_e$: wyliczony stan licznika w dniu wyjazdu, kWh;
- $R_b$: pierwszy odczyt po dniu wyjazdu, kWh;
- $S(e, t_b)$: energia SUPLA od 00:00 dnia wyjazdu do chwili odczytu $t_b$, kWh.

Dla dnia startu sezonu program dodaje energię SUPLA do wcześniejszego odczytu.

Kontrola odczytem licznika:

1. Poza okresem z gośćmi zrób zdjęcie licznika szkutnika.
2. Zapisz odczyt komendą `energy reading`.
3. Uruchom `energy report`.

Wynik: raport podaje różnicę odczytów, energię SUPLA w tym samym czasie i różnicę tych 2 wartości. Różnica 0 kWh ± 1 kWh (2 odczyty ze zdjęć, każdy ± 0,5 kWh) potwierdza zasadę szkutnik = `camp`.

## 8. Raport `energy-charts`

Komenda `energy-charts KATALOG` zapisuje `KATALOG/report.html` i `KATALOG/report.pdf`. Program tworzy PDF przez Chromium w trybie `--headless`.

| Strona | Zawartość |
|---|---|
| 1 | Tabela okresów dla 4 pozycji, wykres miesięcznych kWh, wykres miesięcznych zł. |
| 2 | Spostrzeżenia z danych i wykres 90 dób. |
| 3 | Wykres prognozy z pasmami 80 % i 95 %, tabela prognozy, wykresy zależności od temperatury. |
| 4 | Odchylenia 1, 7 i 30 dób, sekcja szkutnika, kontrola faktur, cena 1 kWh. |
| 5 | Korelacje, profil dni tygodnia, rok do roku, pobór stały. |

Raport używa skali szarości i kreskowania, bo drukarka drukuje tylko na czarno. Tytuł każdego wykresu podaje wniosek z danych.

## 9. Instalacja i konfiguracja

Wykonaj każdy krok w tej kolejności:

1. Skopiuj `energy` i `energy-charts` do `~/.local/bin`.
2. Zapisz login Mój Licznik w `~/.config/energa/credentials`: linia 1 e-mail, linia 2 hasło.
3. Zapisz token SUPLA tylko do odczytu w `~/.config/supla/token`: 1 linia.
4. Ustaw prawa 600 na obu plikach: `chmod 600`.
5. Zapisz punkt pogody w `~/.config/dwm-bar/location`: 1 linia `szerokość długość`.
6. Opcjonalnie zapisz model Open-Meteo w `~/.config/dwm-bar/weather-model`: 1 linia.
7. Uruchom serwis runit `~/.local/sv/energy`.

Tylko właściciel MOŻE mieć prawa do plików z kroku 2 i z kroku 3. Jeżeli grupa lub inni użytkownicy mają prawo do pliku, to program kończy pracę z komunikatem. Jeżeli plik `location` nie istnieje albo ma błędny format, to program używa punktu w centrum Olsztyna. Jeżeli plik `weather-model` nie istnieje, to program używa modelu domyślnego Open-Meteo.

Serwis budzi się co 5 min. Serwis uruchamia `energy fetch`, gdy znacznik `attempt` ma co najmniej 1 h.

Zależności: Python 3 z biblioteką standardową i `chromium` do PDF. Pasek wymaga fontu ze znakami U+2581–U+2588.

## 10. Diagnostyka

| Objaw | Przyczyna | Naprawa |
|---|---|---|
| `Moj Licznik is under maintenance` | Portal Energa ma przerwę. | Poczekaj na kolejne uruchomienie serwisu. |
| `login rejected (check the credentials file)` | Plik `credentials` ma zły login lub złe hasło. | Popraw plik `credentials`. |
| `must be mode 600 (chmod 600 it)` | Plik z danymi logowania ma za szerokie prawa. | Uruchom `chmod 600` na tym pliku. |
| `login form changed (no _antixsrf)` | Portal zmienił formularz logowania. | Popraw funkcję `login()`. |
| `tariff is …, the rates in this script are for G12w` | Licznik ma inną taryfę. | Przepisz stawki i strefy dla nowej taryfy. |
| `expected 1 SUPLA electricity meter` | Konto SUPLA ma 0 liczników albo więcej niż 1 licznik. | Wpisz numer kanału do pola `channel` w `camp.json`. |
| `Open-Meteo refused model …` | Plik `weather-model` ma nazwę spoza listy Open-Meteo. | Popraw nazwę albo usuń plik. |
| `stale since …` na pasku | Dane pozycji mają więcej niż 6 h. | Sprawdź log serwisu `energy`. |
| `szkutnik 0 reading(s), need 2` | Trwa okres z gośćmi, a stan ma mniej niż 2 odczyty. | Zapisz odczyt komendą `energy reading`. |
| `UWAGA: szkutnik większy od całego kempingu` | Odczyty szkutnika i SUPLA są niezgodne w tych dobach. | Sprawdź odczyty na zdjęciach. |
| `różnica: kemping większy od licznika` | SUPLA zmierzyła więcej niż licznik w części dób. | Sprawdź doby z przerwą SUPLA. |
| `fetch failed, keeping old data` | Pobranie licznika nie powiodło się. | Sprawdź sieć i log serwisu. |

## 11. Testy

`energy --test` działa w katalogu tymczasowym i nie czyta stanu. Test sprawdza każdy z tych obszarów:

- strefy G12w ze świętami ruchomymi, ceny, opłaty stałe, dobę 23 h przy zmianie czasu;
- podział licznika, limit stref kempingu, szkutnika, sezony i wyliczony stan licznika;
- backtest, wybór metody, pasma, sumę `all` = `house` + `camp` i odchylenia;
- linie paska, wykresy, szerokość linii i pobieranie pogody bez sieci.

`energy-charts --test` buduje raport ze stanu i porównuje liczby raportu z drugim uruchomieniem `energy` dla tej samej doby. Test sprawdza okresy, prognozy, pasma, odchylenia, szkutnika i faktury. Test sprawdza też brak liczb wpisanych na stałe w zdaniach.

## 12. Prywatność

Repozytorium jest publiczne. NIE WOLNO wpisać do repozytorium żadnej z tych danych:

- danych logowania, tokenu SUPLA i adresu e-mail;
- współrzędnych i adresu obiektu;
- numerów liczników i numerów faktur;
- kwot faktur i rzeczywistych sum kWh lub zł;
- nazwisk i dat pobytu gości;
- plików stanu i raportów `report.html` lub `report.pdf`.
