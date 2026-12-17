<p align="center">
  <img src="https://github.com/user-attachments/assets/0aa49271-1742-43af-a5e3-be9e190a355a" alt="Logo CLEANER by MAG" width="160">
</p>

<h1 align="center">CLEANER by MAG</h1>

<p align="center">
  <img alt="Wersja" src="https://img.shields.io/badge/wersja-2.1.7-blue">
  <img alt="Platforma" src="https://img.shields.io/badge/platforma-Windows%2010%20%2F%2011-0078D6">
  <img alt="Technologia" src="https://img.shields.io/badge/aplikacja-Python%20%2B%20Qt%20%2B%20PowerShell-lightgrey">
</p>

**Aplikacja do głębokiego czyszczenia, naprawy, optymalizacji i zabezpieczania systemu Windows** — z przejrzystym oknem zamiast konsoli, temperaturami na żywo, podglądem tego, ile miejsca zwolni czyszczenie, odczytem zdrowia dysku, samoaktualizacją, raportami i historią podsumowań otwieranymi w programie, zgłaszaniem problemów prosto z aplikacji oraz opcjonalnymi skanerami antywirusowymi. Dostarczana jako jeden plik `.exe`.

Za całe czyszczenie odpowiada ten sam sprawdzony silnik co w wersjach 1.x, 2.0 i 2.1.x, więc kroki i ich kolejność pozostają takie, jakie znasz (w 2.1.3 doszedł jeden nowy, tylko odczytowy krok: zdrowie dysku; wersje 2.1.4, 2.1.5, 2.1.6 i 2.1.7 nie zmieniają liczby kroków).

<p align="center">
  <img alt="Ekran startowy CLEANER by MAG z wyborem trybu" src="https://github.com/user-attachments/assets/6458a4d6-8dba-4d03-89f4-89920e765559" width="760" />
<br>
  <em>Ekran startowy: wybór trybu czyszczenia (Windows 10).</em>
</p>

## Co nowego w wersji 2.1.7

Wersja 2.1.7 to **poprawki widżetu temperatury** i **uczciwsze raportowanie wyniku** w dwóch krokach, które do tej pory potrafiły pisać sukces bez sprawdzenia. Widżet pokazuje **jedną temperaturę „CPU i GPU”** także tam, gdzie biblioteka czujników nie widzi zintegrowanej grafiki Intel (np. UHD 620 w Core i5-8250U), a odczyt karty **NVIDIA** w laptopach z przełączaniem grafiki jest pewniejszy i podaje przyczynę, gdy się nie uda. **Tryb zasilania** (krok 6) i **Naprawa WMI** (krok 38) sprawdzają, czy zmiana naprawdę się udała. Audyt nie zgłasza już fałszywie **„konta bez wymaganego hasła”**, a dziennik nie gubi poleceń silnika przez kolizję zapisu i nie puchnie od pasków postępu DISM. Silnik nadal ma **38 kroków** (tryb Szybki: 29).

- **Jedna temperatura przy zintegrowanej grafice, także gdy biblioteka jej nie widzi**: program czyta nazwy kart graficznych z systemu (`Win32_VideoController`) i rozpoznaje zintegrowaną grafikę (Intel HD / UHD / Iris / Iris Xe / Arc w procesorach, AMD „Radeon(TM) Graphics”, Vega, 780M). Widżet w pasku bocznym, podsumowanie, Historia i Dziennik pokazują wtedy jedną wartość **„CPU i GPU”** z podpisem „Zintegrowana karta graficzna”, zamiast pustego „GPU —” i uwagi „brak czujnika”. Laptop z Intel UHD + NVIDIA nadal ma osobne „GPU”. Zgłoszenie PJXW9M.
- **Pewniejszy odczyt karty NVIDIA**: zapasowy `nvidia-smi` jest próbowany także wtedy, gdy NVML się załadował, ale nie podał temperatury (np. uśpiona karta w Optimusie, laptop z Intel UHD + MX150). Po nieudanej próbie odstęp rośnie (10 s → 30 s → 60 s → 120 s), więc karta nie jest budzona co kilka sekund. `nvidia-smi.exe` jest też szukany w `System32\DriverStore\FileRepository\nv*` (sterowniki DCH).
- **Diagnoza zamiast „brak czujnika”**: gdy karta NVIDIA jest w komputerze, a żaden odczyt nie działa, widżet pisze **„GPU: brak odczytu z karty NVIDIA”**, a podpowiedź wymienia nazwę karty i powody (brak `nvml.dll`, kod błędu, „NVML nie widzi żadnej karty”, brak `nvidia-smi`) oraz wskazówkę (sterownik NVIDIA, uśpiona karta w Optimusie). Ta sama informacja trafia do `system.txt` w paczce zgłoszenia.
- **Tryb zasilania z potwierdzeniem (krok 6, Windows 11)**: dawniej dwa `reg add` mogły kończyć się „Odmowa dostępu”, a program pisał „Tryb zasilania skonfigurowany”. Teraz zmiana idzie przez to samo API, którego używają Ustawienia Windows (`PowerSetActiveOverlayScheme`), zapasowo przez `powercfg /overlaysetactive`, a dopiero potem przez rejestr, i **każdy zapis jest odczytywany z powrotem**. Program pokazuje wiersze „Podłączony” / „Na baterii” tylko dla źródeł, których ustawienie potwierdzono. Gdy potwierdzone jest tylko jedno, pojawia się żółta uwaga **„Tryb zasilania ustawiony tylko częściowo”**, a gdy żadne, błąd **„Nie udało się ustawić trybu zasilania”**.
- **Naprawa WMI z testem klas (krok 38)**: `winmgmt /verifyrepository` sprawdza tylko spójność bazy, a klasy WMI (sieć, dyski) mogą być uszkodzone przy spójnej bazie. Teraz przed i po naprawie program wykonuje test tylko do odczytu (rdzeń, sieć: `Get-NetAdapter` i `Get-NetIPAddress`, dyski: `Get-Disk` i `Get-PhysicalDisk`), a kolejność to: test → `salvage` → test → celowany `mofcomp` uszkodzonych grup → test → pełny reset bazy (tylko przy niespójnej bazie) → test. Komunikat „Naprawiono” pojawia się wyłącznie przy spójnej bazie **i** działających klasach. W przeciwnym razie program zgłasza **„Nie udało się naprawić WMI”** z podpowiedzią (restart, `sfc /scannow`, ostatecznie `winmgmt /resetrepository` po kopii zapasowej). Po każdym `net stop winmgmt` program sprawdza, czy usługa działa, i w razie potrzeby uruchamia ją ponownie.
- **Audyt kont bez fałszywego alarmu (krok 36)**: audyt czytał flagę `PasswordRequired` jako „konto nie ma hasła”, a to tylko ustawienie „system nie wymaga hasła”, często wyłączone przy kontach Microsoft i logowaniu PIN-em / Windows Hello. Teraz konto Microsoft / Azure AD oraz konto z datą ustawienia hasła dostają zwykłą linię informacyjną, a uwaga zostaje tylko dla konta lokalnego, któremu hasła nigdy nie ustawiono. Zgłoszenie 8DXR7N.
- **Dziennik bez kolizji zapisu**: cmd.exe nie mógł otworzyć pliku przekierowania, gdy w tej samej chwili miał go otwartego program, więc polecenie w ogóle nie było uruchamiane (kroki 5, 9, 10, 11, 33 i 34), a krok i tak kończył się „OK”. Od startu silnika do jego zakończenia program nie zapisuje już do `.devlog.txt` — własne wpisy odkłada do pliku pomocniczego i wstawia po zakończeniu pracy silnika (zapis atomowy, z odzyskiwaniem po awarii programu). Dzięki temu linie konsoli nie znikają też podczas długich poleceń (np. wielominutowy DISM). Zgłoszenie 4U957K.
- **Dziennik DISM bez pasków postępu**: wynik `/restorehealth`, `/startcomponentcleanup` i `/analyzecomponentstore` jest czyszczony z klatek paska (sekcja DISM zajmowała 37% dziennika). W zamian co minutę trafia do dziennika jeden wiersz `[DISM]` (albo `[WinSxS]`) ze stanem `dism.exe`, `DismHost.exe` i `TiWorker.exe`. Dochodzą też wpisy diagnostyczne `[PowerMode]` i `[WmiProbe]`.
- **Poprawki błędów**:
  - GPU nie pokazywało temperatury na Intel Core i5-8250U (zgłoszenie PJXW9M),
  - laptop z Intel UHD + NVIDIA zostawał bez odczytu GPU, gdy NVML się ładował, ale nie podawał temperatury,
  - fałszywe „Konto bez wymaganego hasła” w audycie (zgłoszenie 8DXR7N),
  - polecenia silnika nieuruchamiane przez kolizję zapisu do dziennika (zgłoszenie 4U957K),
  - „Tryb zasilania skonfigurowany” i „Baza naprawiona metodą Salvage” pisane bez sprawdzenia wyniku (zgłoszenie 4U957K).

Pełna lista zmian: [wydanie 2.1.7 na GitHubie](https://github.com/dineromagiero/CLEANER-by-MAG/releases/tag/2.1.7).

> **Zmiana wyniku przebiegu w kroku 6:** na komputerach, na których zapis do rejestru dalej będzie odmawiany, drugi tryb zasilania (zwykle bateria, gdy komputer jest w sieci) pozostanie niepotwierdzony. Pojawi się wtedy uwaga „Tryb zasilania ustawiony tylko częściowo”, a przebieg może kończyć się „z uwagami”. To zamierzone: wcześniej było to fałszywe „OK”.

> **Znane ograniczenie:** audyt certyfikatów (krok 36) może w trybie Szybkim wskazać znane urzędy certyfikacji (np. DigiCert Global Root CA, Starfield, Baltimore CyberTrust Root, XBL Xbox Live) albo certyfikat filtrowania ruchu WWW instalowany przez firmę lub szkołę (np. Forcepoint Cloud CA) jako „niestandardowe certyfikaty główne”. To **fałszywy alarm**: Windows dodaje pierwsze z nich na żądanie przez Windows Update, więc lista „domyślnych” jest zbyt wąska. Rozszerzenie listy jest planowane.

<details>
<summary>Co wprowadziła wersja 2.1.6 (kliknij, aby rozwinąć)</summary>

Wersja 2.1.6 to **prawdziwy postęp skanów** i seria poprawek w krokach, które do tej pory wyglądały na zawieszone albo pisały nieprawdę. Skan **Windows Defender** pokazuje czas, odczytane dane i **szacunek na podstawie poprzedniego skanu**, a pasek **kontroli SFC** pokazuje faktyczny procent, a program rozpoznaje **wynik SFC**. Dla **dysków HDD** krok rozpoznania typu dysku nie wygląda już na pominięty, a SMART nie pokazuje „zużycia SSD: 0%”. Silnik nadal ma **38 kroków** (tryb Szybki: 29).

- **Skan Windows Defender z opisem postępu (krok 2)**: dawny pasek był symulowany (zakładał 10 minut i stał na 99%). Teraz co 5 sekund widać upłynięty czas oraz ilość danych odczytanych przez `MsMpEng.exe`. Gdy program zna czas poprzedniego skanu, dopisuje szacunek „X z ok. Y” i rysuje pasek procentowy (maksymalnie 99%). Bez historii pasek jest animowany, a opis wyjaśnia, że Defender nie podaje postępu i że następnym razem będzie szacunek. Czas udanego skanu (co najmniej 2 minuty) jest zapamiętywany w pliku `defender_scan_history.txt` w katalogu programu. Zachowanie skanu bez zmian: nadal jest to skan **szybki** Defendera.
- **Prawdziwy postęp kontroli SFC (kroki 24 i 26)**: pasek pokazuje procent podawany przez `sfc.exe`, a nie wartość liczoną według zegara. SFC wypisuje postęp porcjami, więc pasek może skakać. Zanim SFC poda pierwszy procent, program co 5 sekund pokazuje „Kontrola plików systemowych (SFC) trwa mm:ss…”, a po 3 minutach bez postępu dopisuje wyjaśnienie, że po czyszczeniu po aktualizacjach to bywa długie i nie jest awarią. Po zakończeniu pasek dopełnia się do 100%.
- **Faktyczny wynik SFC**: program nie pisze już zawsze „Pomyślnie zeskanowano!”. Rozpoznaje komunikat SFC (po angielsku i po polsku) i podaje jeden z wyników: brak uszkodzeń, uszkodzenia naprawione, uszkodzenia nienaprawione, SFC nie mógł wykonać kontroli albo wynik nierozpoznany. Podsumowanie na końcu („SFC wstępny” / „SFC końcowy”) bierze wartość z rzeczywistego wyniku.
- **Dyski HDD (zgłoszenie VPR5PF)**: krok rozpoznania typu dysku kończy się komunikatem „Dysk HDD - hibernacja pozostawiona bez zmian…” zamiast pominięcia bez wyjaśnienia. SMART i „Diagnostyka zdrowia” nie pokazują dla HDD zużycia SSD (Windows zwraca tam `0`), tylko dane, które mają sens dla dysku talerzowego (sektory, temperatura, czas pracy, błędy).
- **Licznik aktualizacji programów** pokazuje numer **bieżącego** programu (`1/5` w oknie programu, `01/05` w nakładce), a nie liczbę ukończonych (dawniej `0/5` przy pierwszym programie).
- **Pomarańczowe komunikaty w nakładce**: informacja o 10-sekundowym odliczaniu przed zamknięciem przeglądarek i o ruchu myszy podczas czyszczenia dysku ma kolor numerków licznika (dawniej żółty).
- **Poprawki błędów**:
  - w oknie programu nie było widać opisu postępu skanu Defendera (trafiał do dziennika),
  - pasek SFC kończył na 83%, a wcześniej stał na 0% i wyglądał jak zawieszony,
  - „Zużycie nośnika: n/d” w diagnostyce zdrowia, choć krok SMART podał wynik,
  - znane stany `Invalid property` (uszkodzone WMI Storage) i `Invalid namespace` (BitLocker w systemie bez BitLockera) nie są już raportowane w dzienniku jako `[!] BŁĄD`,
  - w dzienniku, co minutę w trakcie SFC, pojawia się wiersz `[SFC]` ze stanem `sfc.exe` i `TiWorker.exe`.

Pełna lista zmian: [wydanie 2.1.6 na GitHubie](https://github.com/dineromagiero/CLEANER-by-MAG/releases/tag/2.1.6).

</details>

<details>
<summary>Co wprowadziła wersja 2.1.5 (kliknij, aby rozwinąć)</summary>

Wersja 2.1.5 to **nowa strona „Narzędzia”** (dawne „Opcje dodatkowe”) z działami i przyciskami, **jedna temperatura przy zintegrowanej karcie graficznej** oraz poprawki okna **„Zgłoś problem”**: przeciąganie plików, wklejanie obrazów, niskie pole opisu i przycisk „Dodaj”, który wreszcie działa. Silnik nadal ma **38 kroków** (tryb Szybki: 29).

- **Strona „Narzędzia” (dawniej „Opcje dodatkowe”)**: pozycje są podzielone na trzy działy z nagłówkami: **Bezpieczeństwo** (Malwarebytes, Kaspersky KVRT), **Programy i uruchamianie** (aktualizacja programów, autostart) oraz **Tylko podgląd, nic nie zmienia** (podgląd przed czyszczeniem, zajęte miejsce na dysku). Nazwy są prostsze („Skan antywirusowy – Malwarebytes”, „Autostart – programy włączane razem z Windows”), a zamiast plakietek i strzałki każda pozycja ma przycisk z czasownikiem: „Uruchom”, „Sprawdź” albo „Otwórz”. Ikony mają kolor działu (czerwone, pomarańczowe, zielone), autostart ma nową ikonę zasilania, a opis pod tytułem jest krótki: „Kliknij wybraną pozycję, a ruszy od razu!”. Nowa nazwa obowiązuje w menu bocznym, na ekranie Start, w Historii, w Dzienniku i w komunikatach programu.
- **Jedna temperatura przy zintegrowanej grafice**: gdy karta graficzna jest zintegrowana z procesorem i nie ma własnego czujnika (np. Intel HD / UHD / Iris, część APU AMD), program nie pokazuje już „CPU 48 °C | GPU —”. Widżet w pasku bocznym, karta „Temperatury” w podsumowaniu, dymek, Historia i Dziennik pokazują **jedną wartość „CPU i GPU”**. Komputery z kartą dedykowaną albo ze zintegrowaną kartą, która ma własny czujnik, pokazują CPU i GPU osobno jak dotąd.
- **Przeciąganie i wklejanie obrazków w „Zgłoś problem”**: własne obrazki dodasz przyciskiem „Dodaj”, **przeciągając plik** na okno zgłoszenia albo **wklejając obraz ze schowka** (Ctrl+V w polu opisu, np. zrzut z Win+Shift+S). Pliki ponad limit trzech obrazków nie znikają po cichu, program mówi, ile pominął.
- **Niskie pole opisu w „Zgłoś problem”**: po otwarciu okna pole ma ok. 3 wierszy i nie ma paska przewijania, a rośnie razem z tekstem (do ok. 300 px, potem dostaje własny pasek). Po skasowaniu tekstu wraca do małego rozmiaru.
- **Okno „Zgłoś problem” mieści się na niskich ekranach** (np. laptop 1366 × 768): zawartość się przewija, a nagłówek i przyciski „Anuluj / Zapisz / Wyślij” są zawsze widoczne.
- **Poprawki błędów**:
  - przycisk „Dodaj” (własny obrazek) w „Zgłoś problem” nic nie robił od wersji 2.1.4,
  - napisy w oknie „Zgłoś problem” wchodziły na siebie na niskim oknie.

Pełna lista zmian: [wydanie 2.1.5 na GitHubie](https://github.com/dineromagiero/CLEANER-by-MAG/releases/tag/2.1.5).

</details>

<details>
<summary>Co wprowadziła wersja 2.1.4 (kliknij, aby rozwinąć)</summary>

Wersja 2.1.4 to **temperatura procesora AMD Ryzen bez ręcznej instalacji sterownika**, **dokładna karta „Zwolniono”**, **własne obrazki w „Zgłoś problem”** i **filtrowanie wyniku kafelkami**. Naprawia też awarię silnika w kroku 10, fałszywe „Do restartu” w kroku 27 oraz błąd „Brak połączenia” przy sprawdzaniu wersji. Silnik nadal ma **38 kroków** (tryb Szybki: 29).

- **Temperatura procesora bez ręcznej instalacji PawnIO**: na komputerach z procesorem AMD Ryzen odczyt temperatury wymaga sterownika PawnIO. Gdy go w systemie nie ma, program pobiera go sam na czas działania (z weryfikacją skrótu SHA256) i usuwa po zamknięciu, także po awaryjnym zamknięciu programu. Jeśli zainstalowałeś PawnIO wcześniej, program go nie dotyka. Zintegrowana grafika Radeon pokazuje temperaturę tej samej kostki co procesor. Wyłącznik: pusty plik `Tools\PawnIO\disabled.txt`.
- **Dokładne „Zwolniono”**: karta pokazuje sumę rozmiaru faktycznie usuniętych plików, mierzoną tuż przed i po każdym usunięciu, a nie różnicę wolnego miejsca przed i po przebiegu (ta bywała 0 MB, bo w trakcie czyszczenia powstają nowe dane: punkt przywracania, DISM, Defender). W Dzienniku widać, co ile dało.
- **Własny obrazek w „Zgłoś problem”**: do zgłoszenia możesz dołączyć dodatkowo do 3 obrazków (PNG, JPG, BMP, GIF, WEBP), np. zrzut innego okna albo komunikatu o błędzie. Program usuwa z nich metadane (m.in. lokalizację GPS) i nazwę pliku, a zbyt duże zmniejsza. Zawartości obrazka nie zmienia, więc nazwa użytkownika widoczna na zrzucie nie jest ukrywana.
- **Kafelki wyniku filtrują listę**: kafelki Wykonane / Pominięte / Do restartu / Błędy są przyciskami. Kliknięcie zostawia na liście tylko operacje tej kategorii (można zaznaczyć kilka), a filtr obejmuje też panel „Uwagi i podpowiedzi”.
- **Dziennik z konsolą silnika**: każda linia konsoli (także komunikaty cmd.exe) trafia do Dziennika, a przy nieoczekiwanym końcu silnika na końcu jest kod wyjścia i ostatnie 30 linii konsoli.
- **Sprawdzanie wersji podaje prawdziwą przyczynę porażki**: zamiast „Brak połączenia” widać np. „Limit GitHuba”, „Błąd certyfikatu”, „Nie znaleziono wydania” albo „GitHub niedostępny”. Program próbuje trzech dróg (API, strona wydania, PowerShell), a po awarii sam ponawia sprawdzenie za 5 minut (najwyżej 3 razy).
- **Krok 27 wykrywa oczekujący restart od razu** i kończy się „Do restartu”, zamiast czekać do 10 minut na DISM. Poprawiono też fałszywy „restart” zgłaszany przy samym istnieniu klucza `SessionsPending`.
- **Poprawki błędów**:
  - silnik nie kończy już pracy kodem 255 w kroku 10 (nawias w etykiecie `cleanmgr`),
  - karta „Zwolniono” nie pokazuje 0 MB, gdy dziennik jest blisko limitu 1 MB,
  - godziny pracy dysku NVMe w „Zdrowiu dysku” i mniej fałszywych błędów SMART w dzienniku,
  - rozpakowanie biblioteki do odczytu temperatur (`.part`) i odczyt „poza zakresem” na AMD Ryzen,
  - mniej fałszywych alarmów w audycie certyfikatów, w sieci i DNS (klasa WMI karty sieciowej) oraz w dzienniku,
  - komunikat o aktualizacji Edge WebView2 z kodem instalatora i jedną ponowną próbą,
  - okno powitalne na niskich ekranach ma przewijaną listę, a komunikaty mówią o „Dzienniku” zamiast o pliku `.devlog.txt`.

Pełna lista zmian: [wydanie 2.1.4 na GitHubie](https://github.com/dineromagiero/CLEANER-by-MAG/releases/tag/2.1.4).

</details>

<details>
<summary>Co wprowadziła wersja 2.1.3 (kliknij, aby rozwinąć)</summary>

Wersja 2.1.3 dodała nowy krok **„Zdrowie dysku (SMART)”** (silnik ma od niej **38 kroków** zamiast 37) oraz trzy narzędzia w „Opcjach dodatkowych”, które **niczego nie usuwają**: **podgląd przed czyszczeniem**, **zajęte miejsce na dysku** i **zarządzanie autostartem**. Podsumowanie pokazuje, **ile miejsca zwolniono**. Poprawiono też raport energii, okno powitalne i dymek temperatur.

- **Podgląd przed czyszczeniem**: tryb „na sucho”, który liczy, ile miejsca zwolniłoby czyszczenie (pliki tymczasowe, cache przeglądarek i aplikacji, dzienniki, Kosz, pliki Windows Update, Windows.old i inne). Otwierasz go w „Opcjach dodatkowych” albo przyciskiem „Podgląd” w pytaniu „Rozpocząć tryb …?” przed trybem Pełnym i Szybkim. Wyniki pojawiają się na bieżąco, a wolny odczyt WinSxS (DISM) działa w tle i nie blokuje przycisku „Zmierz ponownie”. To oszacowanie, a nie dokładny bilans.
- **Zajęte miejsce na dysku**: pasek zajętości dysku, skan dysku systemowego albo wybranego folderu, widoki „Foldery” (z wchodzeniem w głąb) i „Największe pliki” (40 największych) oraz przycisk „Pokaż”, który otwiera Eksplorer z zaznaczonym elementem. Skan można zatrzymać, a ostatni wynik jest pamiętany do zamknięcia programu (nie jest zapisywany na dysk).
- **Zarządzanie autostartem**: lista programów uruchamianych razem z Windows z przełącznikiem przy każdym, tak jak w Menedżerze zadań. Nic nie jest usuwane, więc każdy program da się włączyć z powrotem. Wpisy ochrony Windows są zablokowane.
- **Zwolnione miejsce w podsumowaniu**: karta „Zwolniono X GB” obok karty „Temperatury” (tryby Pełny, Szybki i Własny). Wynik zapisuje się też w historii.
- **Zdrowie dysku (SMART)**: nowy, osobny krok odczytuje stan samego nośnika (zużycie SSD, rezerwa, realokowane i oczekujące sektory, temperatura, czas pracy, błędy nośnika). Gdy wszystko jest w porządku, w „Uwagach” pojawia się zielona karta „Dysk jest w dobrym stanie” z odczytanymi wartościami. Gdy coś budzi niepokój, dostajesz ostrzeżenie z radą. **Tylko odczyt**, bez punktu przywracania i bez restartu. W trybie Własnym wybierasz go niezależnie od sprawdzenia dysku C: (CHKDSK).
- **Odczyt SMART na trudnych komputerach**: gdy moduł Storage w WMI jest uszkodzony (błąd „Invalid property”), program używa zapasowych ścieżek, a dla dysków NVMe czyta dziennik zdrowia wprost z urządzenia.
- **Raport energii**: gdy `powercfg /energy` nie utworzy pliku, program ponawia próbę w kolejnych folderach, zapisuje komunikaty w dzienniku, a w razie niepowodzenia dodaje do raportu HTML sekcję zastępczą „Zasilanie”.
- **Okno powitalne przy dużej skali ekranu** (np. 200%): znikła pusta przestrzeń między nagłówkiem a opisem.
- **Dymek temperatur** ma szerokość karty i nie ucina już legendy kolorów, także w dużym i w wąskim oknie.
- **„Opcje dodatkowe”**: niższe kafelki, które mieszczą się bez przewijania, a po najechaniu unoszą się jak karty na Start i nie zmieniają wysokości.
- **Kompilacja programu**: „O programie”, dziennik i paczka zgłoszenia pokazują dokładną kompilację. Po uruchomieniu nowej kompilacji znów pojawia się ikona „Co nowego”.

> **Uwaga:** numeracja kroków przesunęła się o 1 od kroku 12 wzwyż (dawne 12–37 to teraz 13–38). Stare wpisy w historii przechowują tylko tytuły kroków, więc nie ma to na nie wpływu.

</details>

<details>
<summary>Co wprowadziła wersja 2.1.2 (kliknij, aby rozwinąć)</summary>

Wersja 2.1.2 była wydaniem poprawkowym: kroki czyszczenia i ich kolejność zostały bez zmian. Zmiany dotyczyły przede wszystkim **aktualizacji programów (winget)**, **dat ostatnich testów i skanów**, **zakończenia przebiegu** (koniec z kodem wyjścia 255 po pełnym czyszczeniu) oraz **bezpieczniejszego pobierania aktualizacji programu**.

- **Aktualizacja programów w dwóch krokach**: program najpierw wyszukuje dostępne aktualizacje (winget) i pokazuje je na liście z polami wyboru: nazwa, ID pakietu, wersja zainstalowana → dostępna. Wszystkie są domyślnie zaznaczone, więc odznacz te, których nie chcesz ruszać (są też przyciski „Zaznacz wszystko” i „Odznacz wszystko”). Aktualizacja rusza dopiero po „Aktualizuj zaznaczone”, a „Pomiń aktualizację” kończy krok bez ruszania czegokolwiek. W trakcie widać, który program jest aktualizowany i ile już za nami (np. „3 z 7”), a na końcu podsumowanie: co się zaktualizowało, co się nie udało, a czego nie wybrano.
- **Data ostatniego testu na Start**: karty Pełny i Szybki pokazują „Ostatni test: rrrr-mm-dd (N dni temu)”. Liczą się tylko przebiegi dokończone, więc przerwany przebieg niczego nie zmienia. Dopóki trybu nie dokończysz ani razu, linii nie ma wcale.
- **Data ostatniego skanu w „Opcjach dodatkowych”**: kafelki Skan Malwarebytes i Skan KVRT pokazują, kiedy skan był ostatnio wykonany (albo „nigdy”).
- **Koniec z kodem wyjścia 255**: po pełnym przebiegu okno mogło kończyć się czerwonym ekranem albo uwagą „Końcowe porządki zakończyły się nieoczekiwanie”. Przyczyną był błąd składni w jednej linii silnika, który przerywał skrypt przed końcowymi porządkami. Po poprawce silnik dochodzi do końca, a **czyszczenie Temp na końcu przebiegu, które dotąd faktycznie się nie wykonywało, zaczyna się wykonywać**. Dziennik zapisuje też znaczniki `[KONIEC]`.
- **Wykluczenia Defendera tylko raz**: nie powtarzają się już na liście „Audyt znalazł N pozycji do przejrzenia”.
- **Pewniejsza samoaktualizacja**: urwane pobieranie nowej wersji nie jest już uznawane za udane. Program porównuje liczbę odebranych bajtów z rozmiarem zapowiedzianym przez serwer i z rozmiarem pliku w wydaniu GitHuba, więc niepełny plik nie podmieni działającego `.exe`.
- **Architektura komputera w zgłoszeniu**: „Zgłoś problem” rozróżnia architekturę komputera od architektury programu i podaje, czy program działa w emulacji.
- **Drobne poprawki**: ikona „i” na karcie „Temperatury”, krótszy napis na plakietce wersji, informacyjne uwagi „brak raportu energii” i „Brak starych sterowników drukarek”, dokładniejszy komunikat o miejscu zapisu nieudanej aktualizacji, jedna linia w ostrzeżeniu o produkcie Kaspersky.

</details>

<details>
<summary>Co wprowadziła wersja 2.1.1 (kliknij, aby rozwinąć)</summary>

Wersja 2.1.1 była wydaniem poprawkowym. Zmiany dotyczyły **historii podsumowań** oraz **aktualizacji programów (winget)**.

- **Importuj — na stałe w historii**: podsumowania zaimportowane na stronie „Historia” (z dziennika, paczki zgłoszenia `.zip` lub pliku `podsumowanie.json`, także z kilku plików naraz) zostają na liście na stałe. Wcześniej znikały po przejściu do innego menu. Zaimportowane wpisy mają chłodniejszy odcień i ikonę „i”, żeby było widać, że pochodzą z importu. Wpisy, które już są w historii, nie są dublowane.
- **Historia już nie znika**: gdy plik historii jest chwilowo zajęty (np. przez antywirus albo OneDrive), lista nie wygląda już na pustą i nic nie jest nadpisywane. Do kopii `.bad` trafia tylko plik z naprawdę uszkodzoną zawartością, a poprawne wpisy z takich kopii wracają do historii przy starcie programu.
- **„Odtwórz z dziennika”**: nowy przycisk na stronie „Historia” dopisuje do listy podsumowania zapisane w dzienniku, których w niej brakuje. Istniejących wpisów nie zmienia i można go klikać wielokrotnie.
- **„Wszystkie programy są aktualne”**: gdy aktualizacja programów w „Opcjach dodatkowych” nie znajdzie nic do zrobienia, w podsumowaniu zobaczysz pozycję „Aktualizacja programów: wszystkie aktualne” i uwagę z wyjaśnieniem — zamiast pustej listy.
- **Programy przenośne aktualizują się**: programy przenośne zmienione poza wingetem (np. yt-dlp, FFmpeg) nie są już pomijane. Program ponawia próbę raz w trybie wymuszonym, a instalator nadal jest weryfikowany. Naprawiono też fałszywy komunikat o problemie z internetem, który pojawiał się przy udanej weryfikacji instalatora.
- **Spójne nazewnictwo**: „Plik diagnostyczny” nazywa się teraz po prostu **„Dziennik”** (w „O programie”, w oknie „Zgłoś problem” i przy imporcie historii).
- **Animowane strzałki** „Zobacz »” na przycisku „Co nowego” w „O programie”.

</details>

<details>
<summary>Co wprowadziła wersja 2.1 (kliknij, aby rozwinąć)</summary>

Zmiany dotyczyły przede wszystkim **temperatur**, **uwag przy krokach**, **zgłaszania problemów**, strony **„Przywracanie”** (dawniej „Odinstaluj”) oraz tego, **gdzie program się instaluje** i na co wskazują skróty w Menu Start.

- **Temperatury na żywo w pasku bocznym**: widżet pokazuje aktualną temperaturę procesora i karty graficznej (odświeżanie co 2 s), także w trakcie czyszczenia. Kolor odczytu zmienia się wraz z progiem, a czerwony delikatnie pulsuje. Kliknięcie widżetu wstrzymuje i wznawia odczyt, a podpowiedź pokazuje źródło wartości albo powód, dla którego czegoś brakuje.
- **Minimalistyczna karta „Temperatury” w podsumowaniu**: jedna cienka linia (**Temperatury  CPU X  GPU X**) ze średnią z całego przebiegu, każda wartość w kolorze progu. Po najechaniu na kartę otwiera się duży dymek ze szczegółami.
- **Statystyki temperatur z całego przebiegu**: zbierane od startu silnika do końca przebiegu, także w trybie Szybkim i w „Opcjach dodatkowych”. Trafiają do historii podsumowań i do dziennika diagnostycznego.
- **Niezawodniejszy odczyt temperatur**: źródła są ułożone warstwowo, a każdy odczyt jest sprawdzany pod kątem sensowności.
- **Uwagi przy krokach**: krok z uwagą ma ikonę dzwonka (w kolorze ważności), a po najechaniu pokazuje dymek z opisem i wskazówką. W podsumowaniu najechanie na operację przewija panel „Uwagi i podpowiedzi” do odpowiedniej karty.
- **Zgłaszanie problemów**: przycisk **„Zgłoś problem”** w pasku bocznym składa paczkę ZIP z opisem i wybranymi plikami diagnostycznymi, którą wysyłasz autorowi jednym kliknięciem — bez zakładania konta i bez GitHuba.
- **Przywracanie ustawień z wyborem elementów**: zaznaczasz, które z **17 elementów** mają wrócić do stanu sprzed optymalizacji, z postępem na żywo i podsumowaniem takim jak po czyszczeniu.
- **Ikona „Co nowego”**: po aktualizacji obok numeru wersji pojawia się ikona nowości, która znika po otwarciu okna „Co nowego”.
- **Stała kopia programu i stały skrót**: program kopiuje się do `C:\Program Files\CLEANER by MAG\CLEANER by MAG.exe` i na ten plik wskazuje skrót w Menu Start. Kolejne aktualizacje podmieniają tylko kopię, więc skrót (także przypięty do Start) nie zmienia celu.
- **Prostszy tryb Własny**: kategorii „Temperatury podzespołów” nie trzeba już wybierać — temperatury pokazuje widżet.

> **Uwaga przy aktualizacji z 2.0:** przy pierwszym uruchomieniu 2.1 skrót został raz przepisany na nową ścieżkę. Jeśli do Start przypięty był sam plik `.exe` z folderu Pobrane (a nie skrót „CLEANER by MAG” z listy programów), trzeba go przypiąć ponownie. Skrót odinstalowania nazywa się **„Odinstaluj”** — stary skrót jest usuwany automatycznie.

</details>

<details>
<summary>Co wprowadziła wersja 2.0 (kliknij, aby rozwinąć)</summary>

CLEANER by MAG przestał być skryptem `.bat` w oknie konsoli i stał się pełnoprawną aplikacją z własnym oknem.

- **Nowy interfejs graficzny**: ciemne okno z paskiem bocznym (wybór trybu, Opcje dodatkowe, Postęp, Raporty, Historia, Przywracanie, O programie), pierścieniem postępu, listą wszystkich etapów i licznikiem „Krok k z N”.
- **Jeden plik `.exe`**: silnik, skrypty pomocnicze i grafiki są w środku — nic nie trzeba rozpakowywać ani pobierać osobno.
- **Uwagi i podpowiedzi**: gdy coś wymaga uwagi, dostajesz opis problemu i wskazówkę, co zrobić, zamiast surowej linii z dziennika. Lista pozycji z audytu bezpieczeństwa (oraz wykluczeń Windows Defender) otwiera się w oknie programu i można ją skopiować.
- **Historia podsumowań**: po każdym zakończonym przebiegu program zapisuje ekran wyniku, a z menu „Historia” otworzysz go ponownie w takiej samej postaci.
- **Raporty i dziennik w programie**: raport HTML, raport TXT i dziennik otwierają się w oknie aplikacji, bez przeglądarki i Notatnika.
- **Opcje dodatkowe na osobnej stronie**: Malwarebytes, KVRT i aktualizację programów (winget) uruchamiasz osobno, w dowolnej chwili.
- **Karty etapów skanów i kafelki programów**: widać, co jest w kolejce, w trakcie, gotowe, pominięte lub zakończone błędem — wraz z powodem pominięcia.
- **Samoaktualizacja** z GitHub Releases, **szybszy start czyszczenia** i **wygodniejsze zamknięcie i restart** (przycisk restartu na ekranie podsumowania, pytanie przy zamykaniu).

</details>

## Spis treści

- [Co nowego w wersji 2.1.7](#co-nowego-w-wersji-217)
- [O programie](#o-programie)
- [Funkcje](#funkcje)
- [Wymagania](#wymagania)
- [Instalacja i pierwsze uruchomienie](#instalacja-i-pierwsze-uruchomienie)
- [Jak wygląda praca z programem](#jak-wygląda-praca-z-programem)
- [Tryby pracy](#tryby-pracy)
- [Co dokładnie robi tryb Pełny](#co-dokładnie-robi-tryb-pełny)
- [Temperatury](#temperatury)
- [Narzędzia](#narzędzia)
- [Raporty i historia czyszczeń](#raporty-i-historia-czyszczeń)
- [Zgłaszanie problemów](#zgłaszanie-problemów)
- [Automatyczna aktualizacja](#automatyczna-aktualizacja)
- [Przywracanie i odinstalowanie](#przywracanie-i-odinstalowanie)
- [Bezpieczeństwo i uwagi](#bezpieczeństwo-i-uwagi)
- [Wsparcie projektu](#wsparcie-projektu)
- [Licencja](#licencja)
- [Autor](#autor)

## O programie

CLEANER by MAG to darmowe narzędzie do porządkowania i optymalizacji Windowsa, dystrybuowane jako pojedynczy plik `.exe` (bez instalatora i bez zależności do ręcznego pobierania — nie potrzebujesz Pythona). Przy pierwszym uruchomieniu program sam kopiuje się do stałego folderu i tworzy wpisy w Menu Start, dzięki czemu kolejne uruchomienia są jednym kliknięciem.

## Funkcje

- **38 kroków** czyszcząco-naprawczo-optymalizacyjnych i zabezpieczających w jednym przebiegu (pełna lista niżej)
- Graficzny interfejs z postępem krok po kroku, pierścieniem postępu i kartami uwag
- 3 tryby czyszczenia (Pełny / Szybki / Własny) oraz osobna strona **„Narzędzia”** (skany, aktualizacja programów, podgląd, zajęte miejsce i autostart) podzielona na działy, z datą ostatniego dokończonego testu przy trybach Pełny i Szybki oraz ostatniego skanu przy Malwarebytes i KVRT
- **Podgląd przed czyszczeniem** — tryb „na sucho”, który liczy, ile miejsca zwolniłoby czyszczenie, niczego nie kasując
- **Zajęte miejsce na dysku** — zestawienie największych folderów i plików z otwarciem lokalizacji w Eksploratorze (tylko odczyt)
- **Zarządzanie autostartem** — włączanie i wyłączanie programów uruchamianych z Windows bez usuwania wpisów
- **Dokładne „Zwolniono”** — karta „Zwolniono X GB” to suma rozmiaru faktycznie usuniętych plików, zapisywana także w historii
- **Zdrowie dysku (SMART)** — odczyt stanu nośnika (zużycie SSD, sektory, temperatura, czas pracy, błędy) z ostrzeżeniami i radami; dla dysków HDD tylko dane, które mają dla nich sens; tylko odczyt
- **Temperatury procesora i karty graficznej na żywo** w pasku bocznym, z osobnymi progami kolorów dla CPU i GPU oraz wyjaśnieniem, gdy odczyt jest niemożliwy (także dla kart NVIDIA); na procesorach AMD Ryzen bez ręcznej instalacji sterownika PawnIO, a przy zintegrowanej karcie graficznej (także takiej, której biblioteka czujników nie wymienia) — jako jedna temperatura „CPU i GPU”
- **Statystyki temperatur z przebiegu** (średnia na karcie, najniższa, najwyższa i średnia w dymku) w podsumowaniu, historii i dzienniku
- Uwagi przy krokach z ikoną dzwonka i dymkiem z opisem oraz powiązaniem z kartą uwag w podsumowaniu
- **Filtrowanie wyniku kafelkami** (Wykonane / Pominięte / Do restartu / Błędy) — filtr obejmuje listę operacji i panel uwag
- **Zgłaszanie problemów** z poziomu programu (paczka ZIP z opisem, zrzutem okna, własnymi obrazkami — dodawanymi przyciskiem, przeciąganiem albo Ctrl+V — i dziennikiem, z ukrywaniem nazwy użytkownika)
- **Przywracanie ustawień z wyborem elementów** (17 pozycji) z postępem na żywo oraz osobne usuwanie raportów i historii
- **Historia podsumowań** dostępna w programie (ostatnie 100 wpisów) — odporna na chwilowe blokady pliku, z **importem** z dziennika, paczki zgłoszenia lub pliku JSON oraz z **odtwarzaniem z dziennika**
- Automatyczne sprawdzanie i pobieranie aktualizacji z GitHub Releases (trzy drogi sprawdzenia, prawdziwa przyczyna porażki, kontrola rozmiaru pobranego pliku), z samopodmianą pliku `.exe`; stała kopia programu i stały skrót w Menu Start
- Tworzenie punktu przywracania systemu przed zmianami
- Wbudowane skanowanie Windows Defender (z czasem, ilością odczytanych danych i szacunkiem na podstawie poprzedniego skanu) i AdwCleaner
- **Kontrola plików systemowych (SFC) z prawdziwym paskiem postępu** i rozpoznawaniem wyniku (brak uszkodzeń / naprawiono / nie udało się naprawić)
- **Potwierdzanie wyniku zamiast zakładania sukcesu** — tryb zasilania (krok 6) i naprawa WMI (krok 38) sprawdzają odczytem, czy zmiana naprawdę się udała
- Opcjonalne skanery na żądanie: **Malwarebytes** i **KVRT** (Kaspersky Virus Removal Tool) — pobierane, uruchamiane i sprzątane automatycznie
- Aktualizacja zainstalowanych programów przez **winget** (Menedżer pakietów Windows) **z wyborem, co zaktualizować**, z automatyczną instalacją winget, jeśli go brakuje, z obsługą programów przenośnych i z powodem pominięcia przy każdym programie, którego nie udało się zaktualizować
- Utwardzanie bezpieczeństwa: reguły ASR, ochrona LSA, zabezpieczenie SMB, blokada autoodtwarzania i makr Office, przywrócenie UAC, audyt persystencji i diagnostyka zdrowia systemu
- Debloat: usuwanie zbędnych aplikacji Windows, wyłączanie zbędnych funkcji, procesów w tle i programów startowych
- Strojenie sieci: DNS, DNS over HTTPS, parametry TCP oraz reset proxy
- Czytelne podpowiedzi przy ponad 50 typowych problemach (brak internetu, wyłączona ochrona systemu, blokada przez antywirus, błędy SFC/DISM, tryb zasilania, WMI i wiele innych)
- Szczegółowy raport HTML (z awaryjnym trybem `.txt`) po każdym przebiegu, otwierany w programie, z dołączonym raportem wydajności energetycznej Windows (a na laptopach też raportem baterii i uśpienia)
- **Dziennik diagnostyczny z konsolą silnika** — przy nieoczekiwanym końcu pracy przyczynę widać na samym końcu dziennika; zapis dziennika nie koliduje z silnikiem, a długie operacje (SFC, DISM) zostawiają w nim po jednym wierszu na minutę zamiast pasków postępu
- Pływająca nakładka z licznikiem kroków, widoczna, gdy okno programu jest zminimalizowane lub nie ma fokusu
- Blokada uśpienia komputera („keep-awake”) na czas długich operacji
- Samoinstalacja w Menu Start (aplikacja, skrót do raportów, skrót „Odinstaluj”)
- Pełny deinstalator z opcją przywrócenia ustawień sprzed instalacji
- Okno dopasowujące się do rozdzielczości i skalowania ekranu (m.in. 1920x1080 przy 125%)

## Wymagania

- Windows 10 lub Windows 11
- Uprawnienia administratora (program sam o nie poprosi przez okno UAC, jeśli ich zabraknie; bez nich nie da się też odczytać temperatury procesora)
- PowerShell (wbudowany w system — silnik intensywnie z niego korzysta)
- Połączenie z internetem — potrzebne do sprawdzania aktualizacji, skanów AdwCleaner/Defender, pobierania Malwarebytes/KVRT oraz jednorazowego pobrania biblioteki czujników LibreHardwareMonitor (odczyt temperatur procesora) i, na procesorach AMD Ryzen bez zainstalowanego sterownika, instalatora PawnIO

## Instalacja i pierwsze uruchomienie

1. Pobierz najnowszy plik `.exe` (`CLEANER.by.MAG.v<wersja>.exe`) z zakładki [Releases](https://github.com/dineromagiero/CLEANER-by-MAG/releases/latest) i uruchom go z dowolnego folderu.
2. Jeśli program nie ma uprawnień administratora, pokaże przycisk **Uruchom jako administrator** i poprosi o potwierdzenie w oknie UAC (albo kliknij plik prawym przyciskiem myszy → **Uruchom jako administrator**).
3. Przy pierwszym uruchomieniu program kopiuje się do `C:\Program Files\CLEANER by MAG\CLEANER by MAG.exe` (nazwa pliku jest zawsze taka sama, bez numeru wersji) i tworzy wpisy w Menu Start (`CLEANER by MAG`): skrót do aplikacji, do folderu raportów oraz **„Odinstaluj”**. Zobaczysz też krótkie okno powitalne z opisem nowej odsłony (pokazuje się tylko raz; później znajdziesz nowości w „O programie” → „Co nowego”).
4. Kolejne uruchomienia wykonuj ze skrótu w Menu Start — program sam sprawdzi, czy jest aktualny. Skróty (także przypięty do Start) wskazują na stałą kopię, więc pobrany plik możesz usunąć. Uruchomienie nowszego pliku `.exe` (z dowolnej nazwy i folderu) tylko podmienia tę kopię; starszy plik nigdy nie nadpisze nowszej kopii.
5. Jeśli skopiowanie się nie uda (np. brak uprawnień), skróty wskażą bieżący plik — wtedy nie przenoś go ani nie usuwaj. Przyczynę zapisuje plik `%TEMP%\cleaner_mag_install.log`.

## Jak wygląda praca z programem

1. **Wybierz tryb** na ekranie startowym (karty: Pełny, Szybki, Własny, Narzędzia). Karty Pełny i Szybki pokazują na dole datę ostatniego dokończonego przebiegu danego trybu. Przed startem program przypomina, że zostaną zamknięte przeglądarki, a folder `Windows.old` (jeśli istnieje) zostanie trwale usunięty. W pytaniu „Rozpocząć tryb …?” przycisk **„Podgląd”** pokazuje, ile miejsca zwolniłoby czyszczenie — po jego zamknięciu wraca to samo pytanie.
2. **Obserwuj postęp** na stronie „Postęp”: pierścień pokazuje ogólny postęp, lista pokazuje wszystkie etapy i ich stany, a licznik — „Krok k z N”. Przy długich krokach (skan Windows Defender, kontrola SFC) pod tytułem kroku widać krótki opis tego, co się dzieje. Możesz przerwać operację przyciskiem „Przerwij”, ale przerwanie w trakcie pracy może zostawić część ustawień w stanie pośrednim (np. usługi Windows Update), więc zalecane jest dokończenie. Widżet temperatur w pasku bocznym działa przez cały czas.
3. **Przeczytaj wynik**: ekran „Wszystko gotowe” lub „Zakończono z uwagami” pokazuje wykonane i pominięte operacje, elementy wymagające restartu, błędy, czas, kartę temperatur oraz kartę „Zwolniono”. Kafelki liczników (Wykonane / Pominięte / Do restartu / Błędy) są przyciskami: kliknięcie zostawia na liście i w panelu uwag tylko operacje danej kategorii (można zaznaczyć kilka, ponowne kliknięcie odznacza). Panel „Uwagi i podpowiedzi” tłumaczy, co oznacza każdy problem i co z nim zrobić — najechanie na operację z dzwonkiem przewija go do właściwej uwagi. Każde podsumowanie trafia też do strony „Historia”.
4. **Zrestartuj komputer** przyciskiem na ekranie podsumowania, jeśli program to zaleca (czyszczenie zmieniło system albo Windows czeka na restart).

Podczas operacji pozostałe pozycje menu są zablokowane, a pasek boczny pokazuje, że operacja trwa. Przycisk „Dziennik” i zakładka „Dziennik” na stronie „Postęp” pozwalają zajrzeć w szczegóły techniczne bez opuszczania programu.

## Tryby pracy

| Tryb | Opis |
|---|---|
| **Pełny** (zalecany) | wszystkie 38 kroków |
| **Szybki** (na co dzień) | 29 kroków: pomija skany antywirusowe, naprawę systemu (DISM/SFC), czyszczenie starych sterowników, naprawę Windows Update i optymalizację dysku C:; krok prywatności i reklam (bez wstępnej kontroli plików systemowych) wykonuje |
| **Własny** (ty decydujesz) | wykonuje wyłącznie zaznaczone kategorie (lista niżej) — na stronie postępu widzisz tylko je |
| **Narzędzia** | osobna strona z działami **Bezpieczeństwo** (Malwarebytes, KVRT), **Programy i uruchamianie** (aktualizacja programów, autostart) oraz **Tylko podgląd, nic nie zmienia** (podgląd przed czyszczeniem, zajęte miejsce), uruchamiana niezależnie od czyszczenia |

W trybie **Własnym** zaznaczasz przełącznikami (są przyciski „Zaznacz wszystko” i „Wyczyść”):
1. skan antywirusowy (Windows Defender + AdwCleaner),
2. naprawę systemu (wstępna kontrola plików systemowych + DISM + SFC + porządki w bazie składników — najdłuższy etap),
3. czyszczenie starych sterowników drukarek i urządzeń,
4. naprawę Windows Update,
5. optymalizację dysku C: (defragmentacja lub TRIM, zależnie od typu dysku),
6. sprawdzenie dysku C: (CHKDSK) — z pominięciem limitu „raz na 30 dni”,
7. zdrowie dysku (SMART) — odczyt stanu nośnika (zużycie SSD, sektory, temperatura); tylko odczyt, niezależny od CHKDSK.

Temperatur nie trzeba wybierać — pokazuje je widżet w pasku bocznym, a statystyki z przebiegu pojawiają się w podsumowaniu w każdym trybie. Punkt przywracania systemu (krok 1) jest tworzony, gdy wybierzesz cokolwiek z powyższej listy, z wyjątkiem samego odczytu SMART, który niczego w systemie nie zmienia. Dopóki nie zaznaczysz żadnej kategorii, przycisk „Rozpocznij” jest nieaktywny, a podpowiedź przypomina, że skany i aktualizacja programów są w menu „Narzędzia”. Blok utwardzania bezpieczeństwa i końcowych porządków (kroki 32–38) nie ma jeszcze osobnej kategorii — w trybie Własnym jest zawsze pomijany.

## Co dokładnie robi tryb Pełny

<details>
<summary>Pełna lista 38 kroków (kliknij, aby rozwinąć)</summary>

Poniższe pozycje odpowiadają krokom pokazywanym na liście postępu — część z nich wykonuje po kilka powiązanych czynności naraz.

1. Punkt przywracania systemu i ograniczenie miejsca na kopie w tle (VSS)
2. Skan Windows Defender (szybki skan, z opisem postępu i szacunkiem czasu)
3. Skan AdwCleaner i reset ustawień proxy
4. Harmonogramy zadań, zadania w tle, priorytety procesora i zarządzanie pamięcią
5. Rozpoznanie typu dysku (HDD/SSD)
6. Rozpoznanie urządzenia (laptop / PC) i plan zasilania (na Windows 11 z potwierdzeniem odczytem)
7. Wyłączenie Fast Startup i dopasowanie pliku stronicowania do ilości RAM
8. Pliki tymczasowe, Downloaded Program Files, Minidump, raporty WER, logi instalatorów, folder Prefetch (tylko HDD) oraz cache GPU we wszystkich profilach użytkowników
9. Sieć, DNS (Cloudflare/Google), DNS over HTTPS i parametry TCP
10. Dzienniki zdarzeń i Oczyszczanie dysku
11. Sprawdzenie dysku C: przy następnym uruchomieniu (CHKDSK)
12. Zdrowie dysku (SMART) — odczyt stanu nośnika, tylko odczyt
13. Optymalizacja usług systemowych
14. Timer Resolution / HPET (obniżenie latencji)
15. Optymalizacja rejestru i wyłączenie Narratora
16. Zbędne aplikacje Windows, aktywne godziny (8–23), procesy w tle i autostart
17. Cache przeglądarek i aplikacji
18. Cache Microsoft Teams
19. Cache OneDrive
20. Cache Java / .NET oraz kolejka drukarki (Spooler)
21. Czyszczenie starych sterowników drukarek
22. Usuwanie przestarzałych sterowników PnP
23. Cache Microsoft Store
24. Optymalizacja dostarczania aktualizacji, wyłączenie śledzenia i sugestii, blokowanie reklam i cichych instalacji, wyłączenie historii aktywności, Recall i Copilot oraz wstępne sprawdzenie plików systemowych (SFC)
25. DISM RestoreHealth (naprawa obrazu systemu)
26. SFC — kontrola plików systemowych
27. Oczyszczenie bazy składników (porządki w WinSxS) — gdy system czeka na restart, krok wykrywa to od razu i kończy się wynikiem „Do restartu”
28. Głęboka naprawa i reset Windows Update
29. Optymalizacja Funkcji Windows i logi CBS
30. Trwałe usunięcie folderu `Windows.old` (jeśli istnieje)
31. Defragmentacja / TRIM dysku C: (dopasowane do typu dysku)
32. Utwardzanie Windows Defender i reguły ASR (Attack Surface Reduction)
33. Utwardzanie systemu, kont i protokołów — ochrona LSA/poświadczeń, wyłączenie LLMNR/NetBIOS/WPAD, zabezpieczenie SMB, blokada autoodtwarzania, przywrócenie UAC do najwyższego poziomu, blokada makr Office pobranych z internetu, widoczność rozszerzeń plików
34. Optymalizacja karty graficznej (planowanie sprzętowe, Game DVR), dysku (NTFS), sieci i USB
35. Konfiguracja Czujnika pamięci (Storage Sense) i cyklicznego zadania konserwacji
36. Kontrola bezpieczeństwa — audyt persystencji i bezpieczeństwa (tylko raportuje, niczego nie usuwa)
37. Diagnostyka stanu systemu (na laptopach dodatkowo raport kondycji baterii i raport uśpienia, dołączane do raportu końcowego)
38. Finalizacja i raport — zbędne programy startowe, cache ikon/miniatur/czcionek, naprawa Eksploratora Windows, baza WMI (z testem klas WMI) oraz zapis raportu

W oknie programu temperatury nie mają osobnego kroku: statystyki z całego przebiegu (najniższa, najwyższa, średnia) zbiera widżet i trafiają one na ekran podsumowania i do raportu. Dodatkowy, końcowy odczyt temperatur wykonuje tylko silnik uruchamiany z konsoli (bez okna programu).

**Krok 2 (skan Windows Defender)** to skan **szybki** (`MpCmdRun -Scan -ScanType 1`). Defender nie udostępnia procentowego postępu skanu, więc program pokazuje to, co da się zmierzyć: upłynięty czas i ilość danych odczytanych przez `MsMpEng.exe`. Gdy zna czas poprzedniego skanu, dopisuje szacunek „X z ok. Y” i rysuje pasek (maksymalnie 99%), a po przekroczeniu poprzedniego czasu pisze wprost, że skan trwa dłużej niż poprzednio. Czas udanego skanu trwającego co najmniej 2 minuty jest zapamiętywany w pliku `defender_scan_history.txt` w katalogu programu (wartości spoza zakresu 2 minuty – 48 godzin są ignorowane).

**Krok 5 (rozpoznanie typu dysku)**: na dysku HDD krok kończy się wynikiem „Dysk HDD - hibernacja pozostawiona bez zmian, bo wyłączamy ją tylko na SSD” (to wynik pozytywny, nie pominięcie). Gdy typu nie da się ustalić, program zakłada SSD, wyłącza hibernację i mówi o tym wprost.

**Krok 6 (tryb zasilania, Windows 11)**: program zmienia tryb zasilania przez to samo API, którego używają Ustawienia Windows (`PowerSetActiveOverlayScheme`, osobno dla zasilania z sieci i z baterii), zapasowo przez `powercfg /overlaysetactive`, a dopiero potem przez rejestr, i **odczytuje każdy zapis z powrotem**. Wiersze „Podłączony” / „Na baterii” są pokazywane tylko dla źródeł, których ustawienie potwierdzono. Oba potwierdzone kończą krok komunikatem „Tryb zasilania skonfigurowany i sprawdzony”. Gdy potwierdzone jest tylko jedno, pojawia się żółta uwaga „Tryb zasilania ustawiony tylko częściowo”, a gdy żadne — błąd „Nie udało się ustawić trybu zasilania”. Plan bazowy „Zrównoważony” jest wypisywany tylko wtedy, gdy polecenie zakończyło się powodzeniem. Gałęzie Windows 10 i komputera stacjonarnego bez zmian. Szczegóły (kody i odczyty) są w dzienniku we wpisach `[PowerMode]`.

**Krok 12 (zdrowie dysku)** sprawdza dysk systemowy: zużycie SSD, rezerwę, realokowane i oczekujące sektory, temperaturę, czas pracy i błędy nośnika. Gdy wszystko jest w porządku, w „Uwagach i podpowiedziach” pojawia się zielona karta „Dysk jest w dobrym stanie” z odczytanymi wartościami (w tym z godzinami pracy dysku NVMe). Gdy coś budzi niepokój (m.in. zużycie SSD od 80%, realokowane lub oczekujące sektory, stan „Warning” / „Unhealthy” według Windows, przewidywana awaria), dostajesz osobną uwagę z radą o kopii ważnych plików. Jeśli odczyt się nie uda (np. maszyna wirtualna, kontroler RAID, część dysków USB), pojawia się informacyjna uwaga, która nie psuje wyniku. **Dla dysków HDD** zużycie nośnika jest pomijane (Windows zwraca tam `0`, co nie ma sensu dla dysku talerzowego): zostają sektory, temperatura, czas pracy i błędy, a w „Diagnostyce zdrowia” pole „Zużycie nośnika” pokazuje „nie dotyczy (dysk HDD)”. Gdy odczyt przez Windows Storage zawodzi, a krok SMART podał zużycie, diagnostyka zdrowia (krok 37) korzysta z tego wyniku zamiast pokazywać „n/d”.

**Kroki 24 i 26 (kontrola SFC)**: pasek pokazuje faktyczny procent podawany przez `sfc.exe`. SFC wypisuje postęp porcjami, więc pasek może skakać — to cecha narzędzia. Dopóki SFC nie poda pierwszego procentu, program co 5 sekund pokazuje „Kontrola plików systemowych (SFC) trwa mm:ss…”, a po 3 minutach bez postępu wyjaśnia, że po czyszczeniu po aktualizacjach to bywa długie i nie jest awarią (SFC czeka wtedy na `TiWorker.exe`). Po zakończeniu program rozpoznaje wynik i podaje jeden z komunikatów: „Nie znaleziono uszkodzonych plików systemowych”, „Znaleziono uszkodzone pliki systemowe i naprawiono je”, „SFC znalazł uszkodzone pliki systemowe, których nie udało się naprawić” (w kroku 26 jako błąd z uwagą o lokalizacji `CBS.log`; w kroku 24 jako ostrzeżenie, bo DISM w kroku 25 może to naprawić) albo „SFC nie mógł wykonać kontroli”. Co minutę do dziennika trafia wiersz `[SFC]` ze stanem `sfc.exe` i `TiWorker.exe`.

**Kroki 25 i 27 (DISM)**: w dzienniku wynik DISM nie zawiera klatek paska postępu (zostaje tekst DISM i informacja, ile klatek pominięto), a co minutę pojawia się wiersz `[DISM]` ze stanem `dism.exe`, `DismHost.exe` i `TiWorker.exe`. Analiza składników w kroku „WinSxS” zostawia analogiczne wpisy `[WinSxS]`.

**Krok 27 (porządki w składnikach systemu)**: przed uruchomieniem DISM silnik sprawdza, czy system czeka na restart (plik `WinSxS\pending.xml` albo klucz `RebootPending`). Jeśli tak, krok kończy się od razu wynikiem „Do restartu” (zamiast czekać do 10 minut na DISM), a program proponuje restart komputera.

**Krok 36 (audyt)**: w trybie Szybkim audyt certyfikatów może wskazać znane, legalne urzędy certyfikacji (np. DigiCert Global Root CA, Starfield, Baltimore CyberTrust Root, XBL Xbox Live) albo certyfikat filtrowania ruchu WWW instalowany przez firmę lub szkołę (np. Forcepoint Cloud CA) jako „niestandardowe certyfikaty główne”. To fałszywy alarm — Windows dodaje pierwsze z nich na żądanie przez Windows Update. **Audyt kont**: flaga „system nie wymaga hasła” sama nie oznacza konta bez hasła, więc dla takiego konta audyt dodatkowo pyta `Get-LocalUser`. Konto Microsoft / Azure AD i konto z datą ustawienia hasła dostają zwykłą linię informacyjną (bez uwagi). Uwaga „Konto bez wymaganego hasła” zostaje tylko dla konta lokalnego, któremu hasła nigdy nie ustawiono. Gdy `Get-LocalUser` jest niedostępny (np. niektóre wydania Server), zostaje dotychczasowa uwaga, a konto lokalne, któremu hasło ustawiono i potem usunięto, nie zostanie oznaczone.

**Krok 38 (baza WMI)**: kolejność to test klas → (gdy zdrowe: bez zmian) → `salvage` → test → celowany `mofcomp` tylko uszkodzonych grup (sieć: `NetAdapterCim*.mof` i `NetTCPIP*.mof`, dyski: `storagewmi*.mof`) → test → pełny reset bazy i rejestracja, **tylko gdy baza jest niespójna** → test. Test jest tylko do odczytu i obejmuje rdzeń (`Win32_OperatingSystem`), sieć (`Get-NetAdapter`, `Get-NetIPAddress`) oraz dyski (`Get-Disk`, `Get-PhysicalDisk`); brak polecenia w systemie to „nie dotyczy”, a nie usterka. „Naprawiono bazę WMI” program pisze wyłącznie przy spójnej bazie i działających klasach. W przeciwnym razie zgłasza „Nie udało się naprawić WMI” (w podsumowaniu „BŁĄD Naprawa WMI”) z podpowiedzią: restart, `sfc /scannow`, ostatecznie `winmgmt /resetrepository` po kopii zapasowej. Po każdym `net stop winmgmt` program sprawdza, czy usługa działa, i w razie potrzeby uruchamia ją ponownie. Szczegóły są w dzienniku (`WMI_REPO_OK`, `WMI_CLASS_OK` oraz wpisy `[WmiProbe]`).

</details>

## Temperatury

**Widżet w pasku bocznym** pokazuje aktualną temperaturę procesora (CPU) i karty graficznej (GPU), odświeżaną co 2 s — także w trakcie czyszczenia. Kolor kropki przy odczycie zależy od progu, a czerwony odczyt delikatnie pulsuje. Progi są osobne dla CPU i GPU, bo ta sama temperatura znaczy co innego (karta graficzna zaczyna zwalniać wcześniej):

| Kolor | CPU | GPU |
|---|---|---|
| zielony | poniżej 65 °C | poniżej 60 °C |
| pomarańczowy | od 65 °C | od 60 °C |
| czerwony | od 80 °C | od 75 °C |

Brak odczytu jest szary. Kliknięcie widżetu wstrzymuje i wznawia odczyt, a w podpowiedzi widać źródło wartości oraz — gdy czegoś brakuje — przyczynę (np. brak uprawnień administratora, nieudane załadowanie biblioteki czujników, brak sterownika PawnIO, procesor wykryty bez udostępnionej temperatury, brak odczytu z karty NVIDIA).

**Skąd pochodzą odczyty** (źródła są sprawdzane po kolei, a każdy odczyt trafia przez test sensowności; wartości spoza zakresu, w tym zerowe i od 125 °C wzwyż, są odrzucane):

- **karta graficzna**: NVML (biblioteka sterownika NVIDIA) → LibreHardwareMonitor (AMD / Intel) → `nvidia-smi`; zintegrowana grafika Radeon (APU) nie ma własnego czujnika, więc pokazuje temperaturę tej samej kostki co procesor,
- **procesor**: LibreHardwareMonitor (Package / Tdie / Tctl) → strefy termiczne ACPI (wartość przybliżona).

Biblioteka LibreHardwareMonitor jest pobierana raz do trwałego folderu, a proces pomocniczy działa przez cały czas pracy widżetu.

**Karty NVIDIA i zapasowy `nvidia-smi`.** `nvidia-smi` jest próbowany, gdy brakuje odczytu GPU, a w komputerze jest karta NVIDIA (rozpoznawana z biblioteki czujników albo z nazw kart w systemie), oraz gdy NVML się nie załadował. Dotyczy to także laptopów z przełączaniem grafiki (Intel UHD + NVIDIA, np. MX150), w których NVML bywa załadowany, ale uśpiona karta nie podaje temperatury. Po każdej nieudanej próbie odstęp rośnie (10 s → 30 s → 60 s → 120 s), a sukces wraca do 10 s, więc uśpiona karta nie jest budzona co kilka sekund. `nvidia-smi.exe` jest szukany w `System32`, `NVSMI` oraz w `System32\DriverStore\FileRepository\nv*` (sterowniki DCH; wybierany najnowszy). Komputer bez karty NVIDIA nie uruchamia `nvidia-smi`. Gdy karta NVIDIA jest w systemie, a żaden odczyt nie działa, widżet pisze **„GPU: brak odczytu z karty NVIDIA”** (to usterka odczytu, a nie komputer bez czujnika), a podpowiedź wymienia nazwę karty, powody (brak `nvml.dll`, kod `nvmlInit`, „NVML nie widzi żadnej karty”, kody błędów uchwytu i temperatury, brak `nvidia-smi`, wyjście bez liczby, odczyt z biblioteki czujników) i wskazówkę (sterownik NVIDIA, uśpiona karta w Optimusie). Ta sama informacja trafia do linii diagnostycznej w `system.txt`.

**Zintegrowana karta graficzna — jedna temperatura.** Gdy w komputerze są wyłącznie karty zintegrowane z procesorem (Intel HD / UHD / Iris / Arc w procesorach, AMD „Radeon Graphics”, Vega, 780M i podobne), a żadna z nich nie ma własnego czujnika, GPU leży w tym samym układzie co CPU i osobny odczyt nie istnieje. Program pokazuje wtedy **jedną temperaturę „CPU i GPU”**: w pasku bocznym jedna pozycja na całą szerokość z linijką „Zintegrowana karta graficzna”, w podsumowaniu i w Historii jedna wartość na karcie „Temperatury”, a w dymku jeden wiersz „Procesor i grafika” z jedną legendą progów (65 / 80 °C). Dziennik ma wtedy jeden wiersz „Procesor i zintegrowana karta graficzna (CPU + GPU)”.

Karty program rozpoznaje z **dwóch źródeł**: z listy sprzętu biblioteki LibreHardwareMonitor oraz z nazw kart graficznych podawanych przez system (`Win32_VideoController`). Drugie źródło jest potrzebne, bo biblioteka nie zawsze wymienia zintegrowaną grafikę (np. Intel UHD 620 w procesorach Core 8. generacji, takich jak i5-8250U). Nazwy klasyfikowane są jako zintegrowane, dedykowane (NVIDIA, Intel Arc A / B, Radeon RX / Pro) albo wirtualne (Microsoft Basic Display, Remote Display, Hyper-V, VMware, VirtualBox, Parsec, DisplayLink itp.), a te ostatnie są pomijane. Jedna temperatura jest pokazywana tylko wtedy, gdy jest co najmniej jedna karta zintegrowana i **żadnej** dedykowanej w żadnym ze źródeł. Komputery z kartą dedykowaną, z kartą zintegrowaną i dedykowaną naraz (laptop Intel + NVIDIA) oraz ze zintegrowaną kartą, która ma własny czujnik, pokazują CPU i GPU osobno jak dotąd. Gdy program nie zna sprzętu, niczego nie zgaduje. Starsze wpisy Historii (sprzed 2.1.5) zostają bez zmian i nadal pokazują „GPU niedostępne”. Przy jednej temperaturze odczyt jest zwykle przybliżony (strefy ACPI), a źródło widać w podpowiedzi.

**Procesory AMD Ryzen i sterownik PawnIO.** Na Ryzenach LibreHardwareMonitor czyta temperaturę przez sterownik PawnIO. Gdy go w systemie nie ma, program:

- pobiera oficjalny instalator PawnIO (raz, do `Tools\PawnIO`) i sprawdza jego skrót SHA256,
- instaluje sterownik po cichu na czas działania programu i usuwa go po zamknięciu (także po awaryjnym zamknięciu — pilnuje tego ukryty „stróż”, a po awarii sprząta następne uruchomienie),
- **nie dotyka** sterownika, jeśli zainstalowałeś go sam.

Wymaga to uprawnień administratora. Instalowanie sterownika wyłączysz pustym plikiem `Tools\PawnIO\disabled.txt`.

**Karta „Temperatury” w podsumowaniu** to jedna cienka linia: **Temperatury  CPU X  GPU X** (przy zintegrowanej grafice: **CPU i GPU X**) — średnia z całego przebiegu, każda wartość w kolorze progu. Mała ikona „i” na końcu linii (pulsuje tylko do pierwszego najechania) podpowiada, że **po najechaniu na kartę** otwiera się duży dymek ze szczegółami: tabela z trzema kolumnami (**Najniższa, Najwyższa, Średnia**), godziny pomiarów, liczba odczytów, okres pomiarów i legenda kolorów. Dymek ma szerokość karty (legenda zawija się w razie potrzeby do dwóch linii), a w najwęższym oknie wystaje po równo z obu stron. Karta opiera się wyłącznie na pomiarach zebranych w trakcie całego przebiegu — gdy ich nie ma (np. nie udało się odczytać ani temperatury procesora, ani karty graficznej), karty nie ma wcale.

Statystyki są zbierane od startu silnika do końca przebiegu, także w trybie Szybkim i w „Narzędziach”. Przywracanie ich nie liczy. Zapisują się w historii podsumowań oraz w dzienniku (sekcja „Temperatury w trakcie przebiegu”).

## Narzędzia

Dostępne na osobnej stronie „Narzędzia” (dawniej „Opcje dodatkowe”) — w dowolnej chwili, bez czyszczenia systemu. Pod tytułem jest krótka wskazówka: „Kliknij wybraną pozycję, a ruszy od razu!”. Pozycje są podzielone na trzy działy z nagłówkami, a ikona każdej ma kolor działu:

| Dział | Pozycje | Przycisk |
|---|---|---|
| **Bezpieczeństwo** (czerwony) | Skan antywirusowy – Malwarebytes; Skan antywirusowy – Kaspersky (KVRT) | „Uruchom” |
| **Programy i uruchamianie** (pomarańczowy) | Aktualizacja programów; Autostart – programy włączane razem z Windows | „Sprawdź”; „Otwórz” |
| **Tylko podgląd, nic nie zmienia** (zielony) | Podgląd przed czyszczeniem; Zajęte miejsce na dysku | „Sprawdź”; „Otwórz” |

Kliknąć możesz cały kafelek (myszą, Enterem albo Spacją), przycisk z czasownikiem po prawej tylko podpowiada, co się stanie. Kafelki są niskie i unoszą się po najechaniu jak karty na stronie Start. Skan Malwarebytes, skan KVRT i aktualizacja programów są też proponowane po zakończeniu czyszczenia — wynik widzisz wtedy od razu, a pytanie o przejście dalej pojawia się dopiero na ekranie podsumowania. Kafelki Malwarebytes i KVRT pokazują pod opisem datę ostatniego skanu („Ostatni test: rrrr-mm-dd (N dni temu)” albo „nigdy”), zgodną z tym, co pamięta silnik. Kliknięcie „Uruchom” przy wybranej opcji startuje właśnie tę jedną opcję, bez dalszych pytań. Skany Malwarebytes i KVRT są pokazywane jako lista kart etapów (Malwarebytes: 4 etapy, KVRT: 3 etapy), a pierścień „Etapy skanu” i nakładka pokazują numer bieżącego etapu.

### Podgląd, zajęte miejsce i autostart

Te trzy pozycje działają w oknie programu, bez udziału silnika czyszczenia. Niczego nie usuwają: podgląd i zajęte miejsce tylko odczytują, a autostart wyłącza programy w sposób, który można cofnąć. Nie otwierają się w czasie pracy silnika ani nad innym oknem.

- **Podgląd przed czyszczeniem** — tryb „na sucho”: liczy, ile miejsca zwolniłoby czyszczenie, odwzorowując to, co naprawdę robi silnik. Otwierasz go tutaj albo przyciskiem „Podgląd” w pytaniu przed trybem Pełnym i Szybkim.
  - **Kategorie**: pliki tymczasowe (Temp wszystkich profili i systemu, Downloaded Program Files), cache przeglądarek (Chromium, Opera, Gecko) i aplikacji (m.in. Discord, Slack, Spotify, Epic, Battle.net, Steam, Teams), cache GPU i zrzuty awarii, Minidump i WER, dzienniki, dzienniki zdarzeń (wartość przybliżona, oznaczona „~”), Kosz, pliki Windows Update (SoftwareDistribution i catroot2) oraz Windows.old.
  - **Poza sumą, tylko informacyjnie**: Prefetch (silnik czyści go wyłącznie na dysku HDD) i WinSxS (rozmiar bazy składników i liczba pakietów, odczyt przez DISM).
  - **Dwie sumy**: „tryb Pełny” liczy wszystkie pozycje, „tryb Szybki” tylko te, które Szybki faktycznie wykonuje (bez Windows Update).
  - **Pomiar**: wyniki pojawiają się na bieżąco, a suma rośnie. Wolny odczyt WinSxS (DISM) działa w tle i nie blokuje przycisku „Zmierz ponownie”, a ponowny pomiar nie uruchamia DISM od nowa. Dowiązania i pliki „tylko w chmurze” (OneDrive) nie są liczone, a foldery bez dostępu są pomijane.
  - **To oszacowanie, nie bilans**: podgląd nie obejmuje m.in. OneDrive, Sklepu Microsoft i dodatkowych kategorii Oczyszczania dysku. Do dziennika trafiają tylko rozmiary kategorii, bez ścieżek i nazw profili.
- **Zajęte miejsce na dysku** — pokazuje, co zajmuje miejsce. U góry jest pasek zajętości dysku, a skan (całego dysku systemowego albo wybranego folderu przez „Inny folder…”) rusza dopiero po kliknięciu „Skanuj”. Pełny skan dysku trwa kilka minut, można go zatrzymać, a wynik częściowy zostaje w oknie.
  - **Widoki**: „Foldery” (wchodzenie w głąb kliknięciem w wiersz i „Wstecz” bez ponownego skanowania, do 4 poziomów) oraz „Największe pliki” (40 największych z całego skanu).
  - **„Pokaż”** otwiera Eksplorer z zaznaczonym plikiem lub folderem.
  - **Pamięć wyniku**: po „Zamknij” i ponownym otwarciu okno pokazuje ten sam wynik, w tym samym widoku i folderze, z dopiskiem o godzinie skanu. Wynik żyje tylko, dopóki działa program, i nie jest zapisywany na dysk.
  - **Pod listą**: liczba plików, czas, liczba folderów bez dostępu, a przy skanie całego dysku uwaga, gdy różnica względem zajętego miejsca przekracza 1 GB (np. System Volume Information). Do dziennika trafiają tylko liczby, bez nazw folderów.
- **Autostart – programy włączane razem z Windows** (okno „Zarządzanie autostartem”) — lista programów uruchamianych razem z Windows z przełącznikiem przy każdym. Zmiana zapisuje się od razu (tak jak w Menedżerze zadań), a gdy zapis się nie uda, przełącznik wraca i pod listą pojawia się powód.
  - **Źródła**: rejestr (`Run` użytkownika i komputera, także 32-bitowy) oraz foldery Autostart (użytkownika i wspólny).
  - **Nic nie jest usuwane**: wyłączony program po prostu nie startuje, a jego wpis zostaje, więc możesz go włączyć z powrotem tutaj, w Menedżerze zadań albo w Ustawieniach Windows. Zmiana działa od następnego logowania, uruchomionych programów program nie zamyka.
  - **Zabezpieczenia**: wpisy ochrony Windows (SecurityHealth i Windows Defender) są zablokowane. Martwe wpisy (plik z polecenia nie istnieje) mają żółtą uwagę. Każda zmiana trafia do dziennika.

### Skany i aktualizacja programów

- **Skan antywirusowy – Malwarebytes** (obsługa ręczna) — pobiera instalator, instaluje program i otwiera go do ręcznego skanu, a po zamknięciu okna automatycznie go odinstalowuje. Jeśli Malwarebytes był już zainstalowany, program po prostu go otwiera (niczego nie pobiera ani nie usuwa). Gdy proces po zamknięciu okna nadal wisi w tle, możesz użyć przycisku **„Wymuś zamknięcie”** (program próbuje kolejno kilku metod, w tym zamknięcia przez ikonę w zasobniku) albo skorzystać z instrukcji „Jak zamknąć ręcznie”.
- **Aktualizacja programów przez winget** — sprawdza, czy Menedżer pakietów Windows (winget) jest dostępny; jeśli go brakuje (np. na edycjach LTSC), oferuje instalację nieoficjalnym sposobem — pobranie najnowszego wydania bezpośrednio z repozytorium `microsoft/winget-cli` na GitHubie. Następnie wyszukuje dostępne aktualizacje i **pokazuje je na liście do wyboru** (nazwa, ID pakietu, wersja zainstalowana → dostępna; domyślnie wszystkie zaznaczone, z przyciskami „Zaznacz wszystko” i „Odznacz wszystko”). Dopiero po kliknięciu **„Aktualizuj zaznaczone”** program aktualizuje wybrane programy po kolei, każdy osobno, a „Pomiń aktualizację” kończy krok bez ruszania czegokolwiek. Postęp pokazuje numer bieżącego programu i nazwę („k z N”, od 1; w oknie programu np. `1/5`, w nakładce `01/05`), a na końcu jest podsumowanie (zaktualizowano / nie udało się / nie wybrano; „zaktualizowano 0 z 5” oznacza liczbę ukończonych aktualizacji). Każdy program ma własny kafelek (w kolejce → pobieranie → instalowanie → gotowe) z wersją obecną i dostępną oraz paskiem pobierania, w którym procent jest odczytywany z usługi Delivery Optimization (a gdy jest niedostępna — z rozmiaru pobieranego pliku).
  - Jeśli program nie zostanie zaktualizowany, kafelek wyjaśnia dlaczego (np. program jest uruchomiony, brak pasującej aktualizacji, wymagana ręczna reinstalacja albo błąd pobierania).
  - **Programy przenośne** (np. yt-dlp, FFmpeg) zmienione poza wingetem — np. przez własną samoaktualizację — są aktualizowane po jednorazowej ponownej próbie w trybie wymuszonym; skrót instalatora jest nadal weryfikowany. Jeśli i to się nie uda, program podpowiada zamknięcie aplikacji lub ponowną instalację.
  - **Microsoft Edge WebView2 Runtime**: gdy instalator zakończy się błędem z zakresu `0x80040700`–`0x800407FF`, program czeka 20 s i ponawia próbę raz. Komunikat podaje właściwą nazwę pakietu i kod instalatora oraz radzi restart komputera.
  - Gdy winget nie znajduje żadnej aktualizacji, ekran wyniku pokazuje **„Aktualizacja programów: wszystkie aktualne”** wraz z uwagą informacyjną (nie zmienia ona podsumowania „Wszystko gotowe”).
- **Skan antywirusowy – Kaspersky (KVRT)** (Kaspersky Virus Removal Tool) — pobiera najnowszą wersję i uruchamia w pełni automatyczny skan w tle, a po zakończeniu sam się usuwa wraz z danymi tymczasowymi (folder `KVRT_Data` jest sprzątany, chyba że na komputerze wykryto zainstalowany pełny produkt Kaspersky — wtedy zostaje nietknięty). Skan, który nie zakończy się w ciągu 90 minut, jest przerywany, a wynik skanu można obejrzeć przyciskiem „Pokaż wynik skanu”.

> ⚠️ **Uwaga:** KVRT może w trakcie skanowania wykryć poważne zagrożenie i **zrestartować komputer bez pytania o zgodę**. Zapisz pracę przed uruchomieniem tej opcji — program blokuje nieoczekiwany restart tylko na czas własnego działania i ostrzega, jeśli KVRT próbował go wymusić.

## Raporty i historia czyszczeń

- Po każdym przebiegu zapisywany jest raport:
  `Dokumenty\CLEANER by MAG\Raport_<data>_<godzina>.html` — czytelny, stylizowany raport HTML. Jeśli jego wygenerowanie się nie powiedzie, program automatycznie zapisuje w zamian awaryjną wersję `Raport_<data>_<godzina>.txt`.
- Strona **„Raporty”** w programie pokazuje listę wszystkich zapisanych raportów (data i godzina, rozmiar) z przyciskami „Otwórz”, „Wersja TXT” i „Otwórz folder”. Raport otwiera się w oknie aplikacji; z podglądu można go nadal otworzyć w przeglądarce.
- Raport zawiera m.in.: datę i tryb, czas trwania, ilość zwolnionego miejsca, dane sprzętowe (CPU/GPU/dysk), wersję i build Windows oraz status każdej operacji (`OK` / `SKIP` / `BŁĄD` / `REST` — wymaga restartu). Jeśli krok 36 (audyt) znajdzie pozycje do przejrzenia, ich lista trafia do tego samego raportu, a w programie otwierasz ją przyciskiem „Pokaż listę”.
- Na końcu raportu dołączany jest raport wydajności energetycznej Windows (`powercfg /energy`), generowany dopiero po zakończeniu pracy i przywróceniu oryginalnych ustawień uśpienia/wygaszania ekranu, dzięki czemu odzwierciedla rzeczywisty stan systemu. Gdy polecenie nie utworzy pliku, program ponawia próbę w kolejnych folderach, a jeśli i to się nie uda, dodaje do raportu sekcję zastępczą „Zasilanie” z komunikatami i podstawowymi danymi o planie zasilania. Na laptopach dołączane są też raport kondycji baterii i raport uśpienia.
- Skrót **„Raporty”** w Menu Start prowadzi bezpośrednio do folderu z raportami.
- Silnik nadal generuje historię ostatnich 20 sesji (ile miejsca zwalniano i ile trwało czyszczenie) na podstawie zapisanych raportów.
- **Dziennik** (`.devlog.txt`) otwierasz w programie przyciskiem „Dziennik” w „O programie”. Jest zapisywany podczas czyszczenia, a jego rozmiar jest ograniczony do 1 MB (najstarsze wpisy są przycinane). Zawiera m.in. wpisy silnika, sekcję „Sprawdzanie wersji (GitHub)”, każdą linię konsoli silnika (`[KONSOLA]`, razem z komunikatami cmd.exe), diagnostykę kontroli SFC (`[SFC]`, wiersz co minutę), DISM (`[DISM]` i `[WinSxS]`, wiersz co minutę), skanu Defendera (`[DefenderScan]`), trybu zasilania (`[PowerMode]`) i testu klas WMI (`[WmiProbe]`). Gdy silnik skończy pracę nieoczekiwanie, na końcu dziennika jest kod wyjścia i ostatnie 30 linii konsoli (`[KONSOLA-KONIEC]`), więc przyczynę widać także w paczce zgłoszenia. Znane, nieszkodliwe stany (np. `Invalid property` przy uszkodzonym WMI Storage albo `Invalid namespace` przy BitLockerze w systemie bez BitLockera) są zapisywane jako zwykła informacja, a nie jako `[!] BŁĄD`. Nagłówek dziennika podaje wersję i dokładną kompilację programu.
  - **Zapis bez kolizji z silnikiem**: od startu silnika do jego zakończenia program nie dotyka `.devlog.txt` — własne wpisy (linie konsoli, wpisy zdarzeń) trafiają do pliku pomocniczego `.devlog.txt.gui` i są wstawiane do dziennika zaraz po zakończeniu pracy silnika. Dzięki temu cmd.exe nie traci możliwości otwarcia pliku przekierowania, a linie konsoli nie znikają podczas długich poleceń. W obrębie kroku linie konsoli znajdują się **przed** wpisami silnika z tego kroku (a nie są z nimi przeplecione); kolejność kroków i ich nagłówków jest bez zmian. Gdy dziennik jest zajęty, wpisy zostają w pliku pomocniczym i są wstawiane przy następnej okazji (także po awarii programu).
  - **DISM w dzienniku**: klatki paska postępu są pomijane (zostaje tekst DISM i informacja, ile klatek pominięto).

### Karta „Zwolniono”

Po przebiegu w trybie Pełnym, Szybkim lub Własnym podsumowanie pokazuje kartę **„Zwolniono X GB”** obok karty „Temperatury” (pod kafelkiem „Błędy”). To **suma rozmiaru faktycznie usuniętych plików**: silnik mierzy rozmiar bezpośrednio przed i po każdym usunięciu i sumuje to, co zniknęło, więc pliki zablokowane i nieusunięte się nie liczą. Dla Oczyszczania dysku (`cleanmgr`) i DISM `/StartComponentCleanup`, których celów nie widać, liczony jest przyrost wolnego miejsca w trakcie tej jednej operacji (od 20 MB). Nie liczą się pliki własne programu (AdwCleaner, KVRT, Malwarebytes, LibreHardwareMonitor, raporty) ani końcowe sprzątanie Temp.

- **Szczegóły w Dzienniku**: `[ZWOLNIONO-POZ]` (co ile dało, od 1 MB), `[ZWOLNIONO]` (suma) i `[ZWOLNIONO-NETTO]` (dawna różnica wolnego miejsca).
- **To rozmiar logiczny plików**, nie „rozmiar na dysku”, więc realnie zwolnione miejsce bywa większe. Suma nie jest zmianą zajętości dysku: może pokazać np. 1 GB, gdy wolne miejsce w tym samym czasie spadło, bo Windows tworzy w trakcie przebiegu punkt przywracania i inne dane.
- Gdy silnik nie poda sumy, karta wraca do różnicy wolnego miejsca na dysku systemowym przed i po przebiegu (nigdy poniżej 0). Gdy pomiaru nie ma (Narzędzia, Przywracanie, starsze wpisy historii), karty nie ma, a temperatury zajmują całą szerokość.

### Historia podsumowań

Strona **„Historia”** przechowuje podsumowania zakończonych przebiegów (Pełny, Szybki, Własny i Narzędzia), razem ze statystykami temperatur, zwolnionym miejscem i powiązaniami operacji z uwagami. Przycisk „Pokaż” otwiera wybrane podsumowanie w tym samym widoku co zaraz po przebiegu (tylko do odczytu, z kafelkami filtrującymi listę), a pojedyncze wpisy lub całą historię można usunąć („Wyczyść historię”). Program przechowuje ostatnie 100 wpisów w pliku `Historia_podsumowan.json` w folderze raportów (`Dokumenty\CLEANER by MAG`). Usunięcie historii nie kasuje raportów z folderu Dokumenty.

- **Importuj** — wczytuje podsumowania z dziennika (`.txt`), paczki zgłoszenia (`.zip`) lub pliku `podsumowanie.json` (można zaznaczyć kilka plików naraz) i dopisuje je do historii **na stałe**. Zaimportowane wpisy mają inny odcień i ikonę „i”. Podsumowania, które już są w historii, nie są dublowane, a dwa różne przebiegi o tym samym czasie zakończenia nie są traktowane jako duplikat. Jedno znalezione podsumowanie otwiera się od razu. To przydatne m.in. przy analizie zgłoszeń przysłanych przez innych użytkowników.
- **Odtwórz z dziennika** — dopisuje do historii podsumowania zapisane w bieżącym dzienniku, których w niej brakuje. Istniejących wpisów nie zmienia i można go klikać wielokrotnie. Odtworzy tylko tyle, ile jest w dzienniku (dziennik jest przycinany do 1 MB, a starsze wersje programu nie zapisywały w nim podsumowań).
- **Odporność na błędy pliku** — chwilowy błąd odczytu (plik zajęty przez antywirus lub OneDrive) jest ponawiany i nigdy nie powoduje nadpisania historii. Do kopii `.bad` trafia tylko plik z faktycznie uszkodzoną zawartością, a przy starcie poprawne wpisy z takich kopii wracają do historii. Przy migracji program szuka też w starym folderze `%USERPROFILE%\Documents\CLEANER by MAG`.

## Zgłaszanie problemów

Przycisk **„Zgłoś problem”** w pasku bocznym otwiera okno, w którym opisujesz, co poszło nie tak (na którym kroku, co się stało, czego się spodziewałeś) i wybierasz, co dołączyć do zgłoszenia. Pole opisu jest na początku niskie (ok. 3 wierszy, bez paska przewijania) i rośnie razem z tekstem, a na niskich ekranach zawartość okna się przewija, podczas gdy przyciski „Anuluj / Zapisz / Wyślij” są zawsze widoczne. Do wyboru masz:

- **zrzut ekranu okna programu** (z podglądem),
- **własny obrazek (dodatkowo)** — do 3 obrazków (PNG, JPG, BMP, GIF, WEBP), np. zrzut innego okna albo komunikatu o błędzie; miniatury widać w oknie, a „Usuń” czyści wybór. Obrazki dodasz **przyciskiem „Dodaj”**, **przeciągając plik** na okno zgłoszenia albo **wklejając obraz ze schowka** (Ctrl+V w polu opisu, także plik skopiowany w Eksploratorze),
- **dziennik** z ostatniego przebiegu,
- **podsumowanie wyniku** (dane ekranu wyniku, żeby autor mógł go odtworzyć),
- **informacje o systemie** (wersja i kompilacja programu, wersja Windows, architektura komputera i informacja, czy program działa w emulacji, uprawnienia administratora, tryb ostatniego przebiegu oraz — gdy widżet nie widzi temperatury procesora albo karty NVIDIA — jedna linia diagnostyczna z przyczyną, a także lista kart graficznych widzianych przez system).

Pozycji, których jeszcze nie ma (np. dziennik przed pierwszym przebiegiem), nie da się wybrać. Z zaznaczonych elementów program składa **paczkę ZIP** i zapisuje ją w folderze `Dokumenty\CLEANER by MAG\Zgloszenia`. Przyciskiem **„Wyślij do autora”** wysyłasz ją bez zakładania konta i bez logowania, opcjonalnie z kontaktem do siebie, jeśli chcesz dostać odpowiedź. Każde zgłoszenie dostaje **sześcioznakowy numer** (np. `AB12CD`), który jest w nazwie pliku ZIP, w notatce w środku i w wiadomości u autora. Zgłoszenia nie trafiają na GitHub.

- **Prywatność**: nic nie wychodzi z komputera automatycznie, tylko po kliknięciu „Wyślij do autora”. Przełącznik **„Ukryj nazwę użytkownika”** (domyślnie włączony) zamienia nazwę użytkownika Windows w dzienniku i podsumowaniu na `<uzytkownik>`, a nazwę komputera na `<komputer>`. Po jego wyłączeniu okno ostrzega, że nazwa zostanie w paczce w niezmienionej postaci, a zrzut ekranu pokazuje to, co widać w oknie.
- **Własne obrazki**: program wczytuje obraz i zapisuje go od nowa, więc znikają metadane (m.in. lokalizacja GPS z EXIF) i nazwa pliku źródłowego. **Zawartość obrazka nie jest zmieniana**, więc nazwa użytkownika widoczna na zrzucie nie jest ukrywana — pod listą jest o tym ostrzeżenie. Obrazek po przygotowaniu może mieć do 3 MB (większy jest zmniejszany), plik źródłowy do 60 MB, a całość paczki mieści się w limicie wysyłki 15 MB. GIF-y animowane trafiają jako pierwsza klatka. Obrazki są w paczce jako `obraz_1.png`, `obraz_2.jpg` itd. i są wymienione w notatce. Pliki ponad limit trzech obrazków nie znikają po cichu — program pokazuje, ile pominął.
- **Przeciąganie plików**: program działa jako administrator, a Windows nie pozwala wtedy przeciągać plików z Eksploratora do jego okna. Dlatego program odblokowuje przeciąganie tylko na czas otwartego okna „Zgłoś problem” i wyłącza je po jego zamknięciu. Wklejanie (Ctrl+V) działa zawsze, więc jest pewną drogą, gdyby przeciąganie z jakiegoś powodu nie zadziałało.
- **Wygoda**: niewysłany opis jest zapamiętywany, więc po zamknięciu okna nie musisz pisać go od nowa. Błąd zapisu lub wysyłki kończy się komunikatem, a nie awarią programu.

## Automatyczna aktualizacja

- Program sprawdza w tle, czy w repozytorium [`dineromagiero/CLEANER-by-MAG`](https://github.com/dineromagiero/CLEANER-by-MAG/releases/latest) jest nowsze wydanie. Wskaźnik w lewym dolnym rogu paska bocznego pokazuje stan: łączenie, problem ze sprawdzeniem (z prawdziwą przyczyną), najnowsza wersja albo dostępna aktualizacja.
- **Trzy drogi sprawdzenia**: API GitHuba, strona `github.com/<repo>/releases/latest` (bez API, daje sam numer wersji) i PowerShell (ten sam sposób co silnik: magazyn certyfikatów Windows, proxy systemowe z PAC i logowaniem). Każda ma własny limit czasu (10 s, 6 s i 25 s), a droga, która nie ma szans, jest pomijana.
- **Prawdziwa przyczyna zamiast „Brak połączenia”**: wskaźnik i „O programie” rozróżniają m.in. brak sieci, błąd DNS, przekroczenie czasu (zapora, antywirus, VPN), błąd certyfikatu, limit zapytań GitHuba, brak wydania i awarię serwera GitHuba („GitHub niedostępny · spróbuj później”). Szczegóły każdej próby (a po porażce także wynik sondy sieci: DNS, czas połączenia TCP, wersja TLS i wystawca certyfikatu) trafiają do Dziennika, do sekcji „Sprawdzanie wersji (GitHub)”.
- **Automatyczne ponowienie**: po błędzie serwera, przekroczeniu czasu, braku sieci albo błędzie DNS program sprawdza wersję ponownie sam za 5 minut (najwyżej 3 razy, tylko gdy wskaźnik nadal pokazuje błąd i nic się nie pobiera).
- Gdy jest nowsza wersja, program pyta, czy ją zainstalować. Przy „Tak” pobiera nowy plik `.exe` (obok bieżącego, z paskiem postępu), zamyka się, podmienia plik za pomocą ukrytego pomocnika i uruchamia nową wersję. Wybierając „Nie”, możesz zaktualizować później, klikając wskaźnik aktualizacji.
- Po zwykłej aktualizacji (a także po uruchomieniu nowej kompilacji programu) obok numeru wersji pojawia się ikona „Co nowego” — znika po otwarciu okna nowości. Przy świeżej instalacji ikony nie ma, bo nowości są wtedy w oknie powitalnym.
- Jeśli samodzielna podmiana nie jest możliwa (np. wydanie zawiera tylko archiwum `.zip`), plik zostaje zapisany w folderze „Pobrane” albo otwierana jest strona wydania.
- Pobieranie jest dozwolone wyłącznie z domen `github.com` i `githubusercontent.com`; przekierowania poza GitHub są odrzucane.
- Pobrany plik musi mieć dokładnie tyle bajtów, ile zapowiedział serwer i ile podaje wydanie GitHuba. Urwane pobieranie jest odrzucane, a dotychczasowy plik zostaje nietknięty, więc niepełny plik nigdy nie podmieni działającego programu.
- Brak połączenia z internetem nie blokuje działania — sprawdzanie aktualizacji jest po prostu pomijane, a wskaźnik pozwala spróbować ponownie.

## Przywracanie i odinstalowanie

Strona **„Przywracanie”** otwiera się z menu bocznego albo skrótem **„Odinstaluj”** w Menu Start (wymaga uprawnień administratora; skrót uruchamia program z parametrem `--uninstall` i przewija stronę na sam dół). Masz tu trzy osobne czynności:

- **Przywróć wybrane** — zaznaczasz, które z **17 elementów** mają wrócić do stanu sprzed optymalizacji: rejestr, usługi Windows, funkcje opcjonalne, BCD, TCP / RSS, DNS, DoH, plik stronicowania, Defender, SMB, NetBIOS, zasilanie kart sieciowych, plan zasilania i hibernacja, Oczyszczanie dysku, zadania harmonogramu, kopie w tle VSS, aplikacje UWP. Dostępne są „Zaznacz wszystko” i „Wyczyść”, licznik „Wybrano n z 17” oraz potwierdzenie z liczbą wybranych elementów. Zadania harmonogramu wracają do swojego dokładnego stanu sprzed zmian (Włączone/Wyłączone), a nie są masowo włączane.
- **Usuń raporty i historię** — bez odinstalowywania programu.
- **Odinstaluj program całkowicie** — pyta, czy przywrócić ustawienia i czy usunąć raporty (razem z nimi znika też historia podsumowań).

Przywracanie wygląda jak tryb Własny: strona „Postęp” pokazuje „Krok k z N” i listę wybranych elementów, pierścień dochodzi do 100%, a nakładka pokazuje licznik k/N. Ekran wyniku podaje faktyczne liczby (wykonane, pominięte, do restartu, błędy), a pozycje z błędem lub pominięte trafiają do jednej uwagi na element, z pełną listą pod przyciskiem. Elementy, których zmiana zadziała w pełni dopiero po restarcie (rejestr, usługi, funkcje opcjonalne Windows, BCD, plik stronicowania, SMB), liczą się do „Do restartu”, a program proponuje restart. Każdy etap ma limit czasu, więc przywracanie nie zawiesi się na pojedynczej operacji; pozycje, których nie udało się przywrócić w limicie, trafiają na listę z podpowiedzią, jak zrobić to ręcznie. Dziennik tej operacji otwierasz przyciskiem **„Otwórz dziennik”** na ekranie wyniku (zapisuje go też plik `cleaner_mag_revert_log.txt` w folderze TEMP).

Pełne odinstalowanie usuwa też wpisy w Harmonogramie zadań i w rejestrze dodane przez program, skróty oraz stałą kopię programu (`C:\Program Files\CLEANER by MAG`). Pobranego pliku `.exe`, z którego uruchomiono program, nie usuwa — zrobisz to ręcznie (informacja o tym jest na stronie „Przywracanie”). Programy, które wyłączyłeś w „Zarządzaniu autostartem”, możesz włączyć z powrotem w Menedżerze zadań — ich wpisy nigdy nie były usuwane.

## Bezpieczeństwo i uwagi

- Program wymaga uprawnień administratora i modyfikuje ustawienia systemowe (rejestr, usługi, DNS, harmonogram zadań, ustawienia zegara/BCD, plik stronicowania).
- Blok utwardzania bezpieczeństwa (kroki 32–33) zmienia też ustawienia sieciowe (SMB, LLMNR/NetBIOS/WPAD) i UAC — w rzadkich przypadkach (stare drukarki lub udziały sieciowe w lokalnej sieci) może to wymagać ręcznej korekty.
- Przed pierwszą pełną optymalizacją tworzony jest **punkt przywracania systemu**, a stan kluczowych ustawień jest zapisywany do ewentualnego przywrócenia na stronie „Przywracanie”.
- Tryby Pełny i Szybki **zamykają otwarte okna przeglądarki** oraz **trwale usuwają folder `Windows.old`**, jeśli istnieje — program informuje o tym przed rozpoczęciem.
- Odczyt zdrowia dysku (SMART), podgląd przed czyszczeniem i zajęte miejsce są **tylko do odczytu** — niczego nie usuwają ani nie zmieniają w systemie. Zarządzanie autostartem wyłącza programy bez kasowania ich wpisów, więc każdą zmianę można cofnąć. Progi ostrzeżeń SMART są ustawione „na wyczucie” i mogą być jeszcze korygowane na podstawie zgłoszeń.
- Skan Windows Defender (krok 2) jest skanem **szybkim**, a Defender nie podaje procentowego postępu — pasek i szacunek czasu opierają się na poprzednim skanie, więc pierwszy skan nie ma szacunku. Kontrola SFC po czyszczeniu po aktualizacjach potrafi trwać długo, bo czeka na usługę serwisowania Windows (`TiWorker.exe`); to nie jest awaria.
- **Tryb zasilania i naprawa WMI** (kroki 6 i 38) potwierdzają wynik odczytem, więc na komputerach, na których Windows odmawia zmiany (np. zapis do rejestru trybów zasilania) przebieg może kończyć się „z uwagami” zamiast fałszywego „OK”. Naprawa WMI nie resetuje bazy automatycznie, gdy baza jest spójna, a uszkodzone są tylko klasy — wtedy, jeśli celowany `mofcomp` nie pomoże, program zgłosi niepowodzenie i podpowie dalsze kroki (restart, `sfc /scannow`, ostatecznie `winmgmt /resetrepository` po kopii zapasowej).
- Po zakończeniu wszystkich kroków program uruchamia krótką (ok. 10 sekund) diagnostykę wydajności energetycznej Windows (`powercfg /energy`) na potrzeby raportu końcowego — to nieszkodliwy, wyłącznie odczytowy pomiar.
- Odczyt temperatur korzysta z biblioteki LibreHardwareMonitor pobieranej jednorazowo z internetu; jeśli Windows Defender ją zablokuje, widżet podaje przyczynę zamiast pustego pola.
- Na procesorach AMD Ryzen program może na czas swojego działania zainstalować sterownik **PawnIO** (oficjalny instalator, weryfikacja SHA256) i usunąć go po zamknięciu. Jeśli sterownik był już w systemie, program go nie zmienia. Możesz to wyłączyć plikiem `Tools\PawnIO\disabled.txt`.
- Aplikacja nie jest podpisana cyfrowo — Windows SmartScreen lub antywirus może wyświetlić ostrzeżenie przy pierwszym uruchomieniu. Pobieraj ją wyłącznie z oficjalnego repozytorium.
- Zamknij ważne, niezapisane prace przed uruchomieniem — zwłaszcza przed skanem KVRT (patrz wyżej) i przed ewentualnym restartem na końcu przebiegu. Zamknięcie okna w trakcie czyszczenia pyta o potwierdzenie, bo przerwanie operacji może zostawić część ustawień w stanie pośrednim.
- Program działa wyłącznie w Windows 10 i 11 — korzysta z narzędzi systemowych (SFC, DISM, PowerShell).

## Wsparcie projektu

Na końcu działania program pyta, czy chcesz postawić autorowi symboliczną kawę (po kliknięciu otwiera się strona w przeglądarce); przycisk „Wesprzyj projekt” jest też dostępny w „O programie”:
👉 [suppi.pl/cleanerbymag](https://suppi.pl/cleanerbymag)

## Licencja

Copyright © 2026 Patryk Magiera. Wszelkie prawa zastrzeżone.

CLEANER by MAG można bezpłatnie pobrać i używać na własne potrzeby.
Bez pisemnej zgody autora nie wolno go sprzedawać, rozpowszechniać,
modyfikować ani publikować jako własnego, poza przypadkami,
na które zezwala prawo.
Program jest udostępniany „tak jak jest”, bez gwarancji. W zakresie
dozwolonym przez prawo autor nie odpowiada za szkody wynikłe z jego
używania.

## Autor

Autor: **MAG** | Wersja: **2.1.7** (29/11/2026)
