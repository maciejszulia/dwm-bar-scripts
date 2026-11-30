# Skrypty paska dwm

[English](README.md)

Skrypty powłoki używane przez lokalną [konfigurację dwmblocks](https://github.com/maciejszulia/dwmblocks/blob/master/blocks.h). Skrypty czytają dane z pamięci podręcznej (limity użycia, prognozy) albo pytają narzędzia pulpitu. Część skryptów zmienia też stan pulpitu. To konfiguracja stacji roboczej, a nie przenośny instalator.

![4 repozytoria tworzą 1 pulpit. Skrypty zasilają dwmblocks, dwmblocks zapisuje tekst statusu, dwm rysuje pasek i odsyła każde kliknięcie jako sygnał; st to terminal.](desktop-stack.pl.svg)

## Skrypty i zależności

| Skrypt | Działanie | Dodatkowe wymagania |
|---|---|---|
| `weather` | Czyta bezpośrednio prognozę w JSON i JSONL i pokazuje po kolei zwięzłe fakty obok 3 dni z `forecast3`; cała sekcja pogody ma stałą szerokość 80 znaków. Wykresy sparkline na najbliższe 24 h (12 słupków po 2 h, znaki U+2581–U+2588) dla temperatury, opadu deszczu albo śniegu i porywów wchodzą do rotacji, jeżeli mieszczą się w całości. Ostrzeżenia według kryteriów IMGW-PIB stopnia 1 (silny wiatr, silny mróz, intensywne opady śniegu, opady marznące, intensywne opady deszczu, przymrozki wiosną) i nagłe zmiany prognozy migają do kliknięcia; `--facts`, `--ack` i `--turn` sterują wyświetlaniem. | `jq`, GNU `date`, pliki prognozy, `next3` z `energy fetch` dla ostrzeżeń na 3 kolejne dni; `pkill` do odświeżenia paska; opcjonalny plik `~/.config/dwm-bar/location` z 1 linią `lat lon` dla godzin wschodu i zachodu słońca. |
| `ping-artix` | Wypisuje wynik z pamięci podręcznej i uruchamia pomiar w tle co najwyżej raz na ustawiony odstęp. | `ping`, `awk`; dostęp sieciowy do `PING_HOST` (domyślnie `artixlinux.org`). |
| `cc-usage` | Czyta najnowsze zapisane limity Claude i oznacza minione godziny resetu znakiem `?`. | `jq`, GNU `date`, `~/.claude/rate_limits.json`. |
| `codex-usage` | Szuka w 20 najnowszych plikach rollout najnowszego wpisu o limicie głównym. | `jq`, GNU `find` i `date`, lokalne logi Codex; obsługuje tylko zapisany kształt danych, więc inna wersja CLI wymaga sprawdzenia. |
| `cpu` | Pokazuje temperaturę CPU, zmiany wykorzystania, częstotliwość i dostępne odczyty wentylatora ThinkPada. Opcjonalne przyciski zapisują żądanie sterowania wentylatorem. | Linuksowe `/proc/stat`, sysfs termiczny `x86_pkg_temp` i sysfs częstotliwości CPU; opcjonalnie `/proc/acpi/ibm/fan`. |
| `gpu` | Wypisuje temperaturę i wykorzystanie GPU. | Sterownik NVIDIA i `nvidia-smi`. |
| `volume` | Czyta głośność; kliknięcia zmieniają głośność albo wyciszenie przez `BUTTON`. | `pactl`, zgodny serwer dźwięku, GNU `grep -P`. |
| `brightness` | Czyta sysfs; kółko myszy zmienia jasność. | Dokładnie 1 pasujące urządzenie podświetlenia; `brightnessctl` i prawo zapisu dla zmian. |
| `brightness-up`, `brightness-down` | Zmieniają jasność i wysyłają sygnał do `dwmblocks`. | `brightnessctl`, `pkill`. |
| `pogoda` | Przekazuje argumenty do `~/agrocamping-recepcja/scripts/pogoda.mjs`. | Node.js i osobna kopia repozytorium recepcji. Jeżeli argumenty wymagają pobrania, to skrypt pobiera pogodę. |
| `energy` | Liczy prąd domu, kempingu i lokatora za 1 licznikiem Energa w taryfie G12w. Dom to licznik Energa minus podlicznik SUPLA. Własny blok paska pokazuje kWh i zł, wykres 14 dób, prognozę z pasmem 80 % i odchylenia od prognozy. `energy backtest` wybiera metodę prognozy dla każdego horyzontu. Dokumentacja: [docs/energy.pl.md](docs/energy.pl.md). | Python 3 z biblioteką standardową; `~/.config/energa/credentials` i `~/.config/supla/token` z prawami 600; serwis runit `energy` uruchamia `energy fetch` co 1 h. |
| `energy-charts` | Zapisuje raport A4 do druku (`report.html`, `report.pdf`) w skali szarości. `energy-charts --test` porównuje liczby raportu z liczbami `energy`. | Python 3, `chromium` do PDF, stan z `energy fetch`. |

`weather` domyślnie czyta `~/.local/state/agrocamping-recepcja/pogoda.json` i sąsiednią historię `.jsonl`. Skrypt nie wywołuje `pogoda`. Skrypt sam nie pobiera prognoz. Osobna usługa utrzymuje pliki prognozy. To repozytorium nie zawiera instalatora ani dowodu harmonogramu tej usługi. Zmienne `WEATHER_CACHE`, `WEATHER_LOG` i `WEATHER_FACTS` zmieniają domyślne ścieżki plików.

## Sprawdzenie offline

`weather --test` używa syntetycznych plików prognozy i uruchamia też `forecast3 --test`. Test stawia atrapę `pkill` na początku `PATH`, więc procedury kliknięć nie wysyłają sygnału do działającego paska. Osobna przestrzeń nazw procesów dodatkowo izoluje test. Na Linuksie z włączonymi nieuprzywilejowanymi przestrzeniami nazw użytkownika:

```sh
unshare --user --map-root-user --pid --fork --mount-proc --net \
  env TZ=Europe/Warsaw ./weather --test
```

W dniu 2026-11-29 ten test zwrócił **78 udanych sprawdzeń** (w tym 10 z `forecast3`) i 0 błędów. Test sprawdza formatowanie, wykresy sparkline, szerokość sekcji, rotację, ostrzeżenia i alerty prognozy, a nie sprzęt ani działające usługi. Dane testowe wschodu i zachodu słońca wymagają jawnej strefy czasowej.

`cpu --test` przekierowuje stan skryptu do tymczasowego katalogu domowego, ale nadal czyta sprzęt; to nie jest syntetyczny test sprzętu. Audyt uruchomił 6 asercji na kopii tymczasowej, w której każda ścieżka sprzętowa wskazywała dane testowe: 6 asercji przeszło.

## Instalacja i zakres

Przejrzyj ścieżki i zależności. Potem zainstaluj tylko potrzebne skrypty i dopasuj `blocks.h` do położenia zainstalowanych skryptów. Nie zastępuj całego katalogu `~/.local/bin`. Towarzyszący blok CPU ma sygnał `0`, więc nie odbiera kliknięć. Jeżeli podłączysz kliknięcia osobno, to `cpu` zapisuje przyciskami 1 i 3 plik `~/.local/state/wiatrak/manual`. Katalog i odbiorca tego pliku wymagają osobnej konfiguracji. Osobna usługa `wiatrak` decyduje, jak to żądanie wpływa na chłodzenie, i nie należy do tego repozytorium. Skrypt `cpu` nie sprawdza zasad bezpieczeństwa termicznego usługi `wiatrak`. Ustaw `XDG_RUNTIME_DIR` na zapisywalny katalog użytkownika dla pamięci podręcznej pomiarów; bez tej zmiennej skrypty używają `/tmp`. Sprzęt i zewnętrzne usługi nadal wymagają przygotowania hosta.

Repozytorium używa listy dozwolonych plików w [.gitignore](.gitignore); pierwotnie lista śledziła wybrane pliki w `~/.local/bin`. Dopisz nowy skrypt do tej listy przed dodaniem skryptu do indeksu, potem sprawdź `git ls-files`. Lista chroni przed przypadkowym dodaniem plików, ale nie skanuje sekretów. Nie commituj logów użycia, plików pamięci podręcznej ani danych logowania.

## Licencja

MIT. Patrz [LICENSE](LICENSE).
