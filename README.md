<p align="center">
  <img src="https://github.com/user-attachments/assets/0aa49271-1742-43af-a5e3-be9e190a355a" alt="Logo CLEANER by MAG" width="160">
</p>

<h1 align="center">CLEANER by MAG</h1>

<p align="center">
  <img alt="Wersja" src="https://img.shields.io/badge/wersja-2.3-blue">
  <img alt="Platforma" src="https://img.shields.io/badge/platforma-Windows%2010%20%2F%2011-0078D6">
  <img alt="Technologia" src="https://img.shields.io/badge/aplikacja-Python%20%2B%20Qt%20%2B%20PowerShell-lightgrey">
</p>

**Aplikacja do głębokiego czyszczenia, naprawy, optymalizacji i zabezpieczania systemu Windows** — z przejrzystym oknem zamiast konsoli, temperaturami na żywo, wyborem aplikacji Windows do usunięcia, podglądem tego, ile miejsca zwolni czyszczenie, odczytem zdrowia dysku, samoaktualizacją, raportami i historią podsumowań otwieranymi w programie oraz zgłaszaniem problemów prosto z aplikacji. Instalowana zwykłym instalatorem.

Silnik czyszczenia został w wersji 2.2 przepisany na **Pythona**. Kroków nadal jest **38**, a zmiany w ich działaniu (m.in. AdwCleaner i Malwarebytes poza czyszczeniem) są opisane niżej.

<p align="center">
  <img alt="Ekran startowy CLEANER by MAG – ciemny motyw" src="https://github.com/user-attachments/assets/f21153f8-2752-4f28-b6b1-4880ff92e271" width="49%" />
  <img alt="Ekran startowy CLEANER by MAG – jasny motyw" src="https://github.com/user-attachments/assets/fce1a09f-50c1-4d98-9a07-9c94e09a1df0" width="49%" />
<br>
  <em>Ekran startowy: motyw ciemny (po lewej) i jasny (po prawej), Windows 10.</em>
</p>

## Co nowego w wersji 2.3

- **Jasny motyw**: w „O programie” przełączasz wygląd na jasny lub ciemny, od razu i bez ponownego uruchamiania.
- **Nowe animacje**: „kometa” i goniące się paski, gdy postęp nie jest znany, radar przy szukaniu aktualizacji programów oraz kafelki przy zmianie aplikacji Windows.
- **Narrator zostaje włączony**: Narratora oraz klawisze trwałe, przełączające i filtrujące program wyłącza tylko po zaznaczeniu przed startem. Jest też przycisk „Zaznacz wszystko”.
- **Czytelniejsze okna list**: „Odinstalowywanie programów” i „Aplikacje Windows” mają ten sam rozmiar, zakładki i kafelek „Szukaj”.
- **Bezpieczniejsze czyszczenie**: błędnie ustawiona zmienna `TEMP` (np. cały dysk) nie powoduje już kasowania danych użytkownika.
- **Poprawiony Czujnik pamięci**: program nie włącza już przez pomyłkę czyszczenia folderu Pobrane.
- **Regulamin 1.1**: dokładniej opisuje tryby Pełny i Szybki; trzeba go zaakceptować ponownie.
- **Poprawki błędów**, m.in. w przywracaniu aplikacji Windows, przycisku „Przerwij” i zgłaszaniu problemów.

Pełna lista zmian: [wydanie 2.3 na GitHubie](https://github.com/dineromagiero/CLEANER-by-MAG/releases/tag/2.3).

## Spis treści

- [Co nowego w wersji 2.3](#co-nowego-w-wersji-23)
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

CLEANER by MAG to darmowe (do własnych potrzeb, także w pracy i w firmie) narzędzie do porządkowania i optymalizacji Windowsa. Instaluje je zwykły instalator, a Pythona ani innych zależności nie trzeba pobierać ręcznie. Program trafia do `Program Files`, a historia, zapisane stany systemu, dziennik i pobrane narzędzia do `%ProgramData%\CLEANER by MAG`.

## Funkcje

- **38 kroków** czyszcząco-naprawczo-optymalizacyjnych i zabezpieczających w jednym przebiegu (pełna lista niżej)
- Graficzny interfejs z postępem krok po kroku, pierścieniem postępu i kartami uwag
- **Jasny i ciemny motyw**, przełączany w „O programie” w dowolnej chwili (domyślnie ciemny)
- 3 tryby czyszczenia (Pełny / Szybki / Własny) oraz osobna strona **„Narzędzia”** podzielona na działy, z datą ostatniego dokończonego testu przy trybach Pełny i Szybki
- **Wybór aplikacji Windows** — włączone zostają, wyłączone są usuwane przy czyszczeniu; można je później przywrócić
- **Odinstalowywanie programów** i **usuwanie pobranych plików** z poziomu programu
- **Ignorowanie alertów** — znane Ci pozycje z audytu i wykluczeń Defendera przestają być zgłaszane jako uwaga
- **Podgląd przed czyszczeniem** — tryb „na sucho”, który liczy, ile miejsca zwolniłoby czyszczenie, niczego nie kasując
- **Zajęte miejsce na dysku** — zestawienie największych folderów i plików z otwarciem lokalizacji w Eksploratorze (tylko odczyt)
- **Zarządzanie autostartem** — włączanie i wyłączanie programów uruchamianych z Windows bez usuwania wpisów
- **Dokładne „Zwolniono”** — karta „Zwolniono X GB” to suma rozmiaru faktycznie usuniętych plików, zapisywana także w historii
- **Zdrowie dysku (SMART)** — odczyt stanu nośnika (zużycie SSD, sektory, temperatura, czas pracy, błędy) z ostrzeżeniami i radami; dla dysków HDD tylko dane, które mają dla nich sens; tylko odczyt
- **Temperatury procesora i karty graficznej na żywo** w pasku bocznym, z osobnymi progami kolorów dla CPU i GPU oraz wyjaśnieniem, gdy odczyt jest niemożliwy (także dla kart NVIDIA); na procesorach AMD Ryzen bez ręcznej instalacji sterownika PawnIO (za Twoją zgodą), a przy zintegrowanej karcie graficznej jako jedna temperatura „CPU i GPU”
- **Statystyki temperatur z przebiegu** (średnia na karcie, najniższa, najwyższa i średnia w dymku) w podsumowaniu, historii i dzienniku
- Uwagi przy krokach z ikoną dzwonka i dymkiem z opisem oraz powiązaniem z kartą uwag w podsumowaniu
- **Filtrowanie wyniku kafelkami** (Wykonane / Pominięte / Do restartu / Błędy) — filtr obejmuje listę operacji i panel uwag
- **Zgłaszanie problemów** z poziomu programu (paczka ZIP z opisem, zrzutem okna, własnymi obrazkami — dodawanymi przyciskiem, przeciąganiem albo Ctrl+V — i dziennikiem, z ukrywaniem nazwy użytkownika)
- **Przywracanie ustawień z wyborem elementów** (17 pozycji) z postępem na żywo oraz osobne usuwanie raportów i historii
- **Historia podsumowań** dostępna w programie (ostatnie 100 wpisów) — odporna na chwilowe blokady pliku, z **importem** z dziennika, paczki zgłoszenia lub pliku JSON oraz z **odtwarzaniem z dziennika**
- Automatyczne sprawdzanie i pobieranie aktualizacji z GitHub Releases (trzy drogi sprawdzenia, prawdziwa przyczyna porażki, kontrola rozmiaru i sumy SHA-256), instalowanej przez instalator
- Tworzenie punktu przywracania systemu przed zmianami
- Wbudowane skanowanie Windows Defender (z czasem, ilością odczytanych danych i szacunkiem na podstawie poprzedniego skanu)
- **Kontrola plików systemowych (SFC) z prawdziwym paskiem postępu** i rozpoznawaniem wyniku (brak uszkodzeń / naprawiono / nie udało się naprawić)
- **Potwierdzanie wyniku zamiast zakładania sukcesu** — tryb zasilania (krok 6) i naprawa WMI (krok 38) sprawdzają odczytem, czy zmiana naprawdę się udała
- Opcjonalne narzędzia na żądanie: **Malwarebytes** i **AdwCleaner** (program je pobiera i otwiera, resztę robisz sam)
- Aktualizacja zainstalowanych programów przez **winget** (Menedżer pakietów Windows) **z wyborem, co zaktualizować**, z automatyczną instalacją winget, jeśli go brakuje, z obsługą programów przenośnych, z odnośnikami do licencji i z powodem pominięcia przy każdym programie, którego nie udało się zaktualizować
- Utwardzanie bezpieczeństwa: reguły ASR, ochrona LSA, zabezpieczenie SMB, blokada autoodtwarzania i makr Office, przywrócenie UAC, audyt persystencji i diagnostyka zdrowia systemu
- Debloat: usuwanie zbędnych aplikacji Windows (według Twojego wyboru), wyłączanie zbędnych funkcji, procesów w tle i programów startowych
- Strojenie sieci: DNS, DNS over HTTPS, parametry TCP oraz reset proxy
- Czytelne podpowiedzi przy ponad 50 typowych problemach (brak internetu, wyłączona ochrona systemu, blokada przez antywirus, błędy SFC/DISM, tryb zasilania, WMI i wiele innych)
- Szczegółowy raport HTML (z awaryjnym trybem `.txt`) po każdym przebiegu, otwierany w programie, z dołączonym raportem wydajności energetycznej Windows (a na laptopach też raportem baterii i uśpienia)
- **Dziennik diagnostyczny z konsolą silnika** — przy nieoczekiwanym końcu pracy przyczynę widać na samym końcu dziennika; zapis dziennika nie koliduje z silnikiem, a długie operacje (SFC, DISM) zostawiają w nim po jednym wierszu na minutę zamiast pasków postępu
- Pływająca nakładka z licznikiem kroków, widoczna, gdy okno programu jest zminimalizowane lub nie ma fokusu
- Blokada uśpienia komputera („keep-awake”) na czas długich operacji
- Jedna kopia programu naraz — ponowne uruchomienie przywołuje otwarte okno
- Skróty w Menu Start (aplikacja, raporty, odinstalowanie) i opcjonalny skrót na pulpicie
- Pełne odinstalowanie z opcją przywrócenia ustawień sprzed optymalizacji
- Okno dopasowujące się do rozdzielczości i skalowania ekranu (m.in. 1920x1080 przy 125%)

## Wymagania

- Windows 10 w wersji 1809 (kompilacja 17763) lub nowszy albo Windows 11
- Uprawnienia administratora (program sam o nie poprosi przez okno UAC, jeśli ich zabraknie; bez nich nie da się też odczytać temperatury procesora)
- PowerShell (wbudowany w system — silnik intensywnie z niego korzysta)
- Połączenie z internetem — potrzebne do sprawdzania aktualizacji, aktualizacji definicji Defendera, pobierania narzędzi (Malwarebytes, AdwCleaner), biblioteki czujników LibreHardwareMonitor i, na procesorach AMD Ryzen, instalatora PawnIO

## Instalacja i pierwsze uruchomienie

1. Z zakładki [Releases](https://github.com/dineromagiero/CLEANER-by-MAG/releases/latest) pobierz `CLEANER.by.MAG.Setup.v<wersja>.zip`, rozpakuj go i uruchom instalator.
2. Potwierdź okno UAC, zaakceptuj [regulamin](REGULAMIN.txt) i zakończ instalację.
3. Uruchom program ze skrótu w Menu Start. Przy pierwszym uruchomieniu zobaczysz krótkie okno powitalne; później nowości znajdziesz w „O programie” → „Co nowego”. Okno powitalne opisuje zasady trybów Pełnego i Szybkiego i ma przycisk „Regulamin”.
4. Jeśli nie uda się odczytać temperatury i może pomóc sterownik PawnIO, program zapyta, czy może go instalować na czas swojej pracy.

**Aktualizacja z 2.2 i 2.2.1:** program sam wykrywa nowe wydanie, pobiera instalator i po Twojej zgodzie go uruchamia. Instalator poprosi o akceptację regulaminu 1.1.

**Aktualizacja ze starszej wersji (2.1.x i wcześniejsze):** program pobiera mały plik `CLEANER.by.MAG.v<wersja>.exe`, który ściąga i sprawdza instalator, a potem go uruchamia. Przed przeniesieniem danych powstaje ich kopia zapasowa ZIP. Pierwsze uruchomienie pokazuje podsumowanie przeniesionych danych.

Po przeniesieniu danych instalator sam usuwa pliki starych wersji, także gdy wybierzesz inny folder instalacji. Kopia zapasowa ZIP zostaje.

## Jak wygląda praca z programem

1. **Wybierz tryb** na ekranie startowym (karty: Pełny, Szybki, Własny, Narzędzia). Karty Pełny i Szybki pokazują na dole datę ostatniego dokończonego przebiegu. Przy pierwszym wyborze jednego z tych trybów program pyta, **które aplikacje Windows zostawić** („Wybierz, co zostawić” / „Kontynuuj z zalecanymi”). Okno przed startem w krótkiej formie ostrzega o skutkach i ma siedem pól, domyślnie odznaczonych: wyłączenie automatycznych aktualizacji przeglądarek, Office i Sklepu, skasowanie dzienników zdarzeń, usunięcie `Windows.old`, ochronę chmurową i wysyłanie próbek w Defenderze, Czujnik pamięci z zadaniem „Konserwacja”, zmianę DNS na Cloudflare i Google oraz wyłączenie Narratora i klawiszy trwałych, przełączających i filtrujących. Bez zaznaczenia program tego nie robi. Przycisk **„Zaznacz wszystko”** zaznacza wszystkie pola naraz (potem zmienia się w „Odznacz wszystko”), a wybór nie jest zapamiętywany na kolejne przebiegi. Pod **„Szczegóły”** jest pełna lista operacji (m.in. kasowanie Kosza i kolejki wydruku, zaostrzenie zabezpieczeń, wyłączane funkcje Windows, np. „Drukuj do PDF”, oraz programy usuwane z autostartu, m.in. OneDrive). Odnośnik **„Podgląd”** pokazuje, ile miejsca zwolniłoby czyszczenie, a **„Aplikacje”** otwiera wybór aplikacji.
2. **Obserwuj postęp** na stronie „Postęp” (pojawia się w menu po uruchomieniu trybu, narzędzia albo przywracania): pierścień pokazuje ogólny postęp, lista pokazuje etapy i ich stany, a licznik — „Krok k z N”. Przy długich operacjach (Defender, DISM, SFC, Oczyszczanie dysku) pod tytułem kroku jest karta z czasem i paskiem. Zakładki „Kroki”, „Dziennik” i „Uwagi” przełączasz w każdej chwili. Operację możesz przerwać przyciskiem „Przerwij”, ale może to zostawić część ustawień w stanie pośrednim, więc zalecane jest dokończenie. Widżet temperatur działa przez cały czas.
3. **Przeczytaj wynik**: ekran „Wszystko gotowe” lub „Zakończono z uwagami” pokazuje wykonane i pominięte operacje, elementy wymagające restartu, błędy, czas, kartę temperatur oraz kartę „Zwolniono”. Kafelki liczników (Wykonane / Pominięte / Do restartu / Błędy) są przyciskami: kliknięcie zostawia na liście i w panelu uwag tylko operacje danej kategorii (można zaznaczyć kilka, ponowne kliknięcie odznacza). Panel „Uwagi i podpowiedzi” tłumaczy, co oznacza każdy problem i co z nim zrobić — najechanie na operację z dzwonkiem przewija go do właściwej uwagi. Każde podsumowanie trafia też do strony „Historia”.
4. **Zrestartuj komputer** przyciskiem na ekranie podsumowania, jeśli program to zaleca (czyszczenie zmieniło system albo Windows czeka na restart).

Podczas operacji „Narzędzia” i „Przywracanie” są wyszarzone, a „Start” pokazuje „Operacja w toku”. Zakładka „Dziennik” na stronie „Postęp” pozwala zajrzeć w szczegóły techniczne bez opuszczania programu.

## Tryby pracy

| Tryb | Opis |
|---|---|
| **Pełny** (zalecany) | wszystkie 38 kroków |
| **Szybki** (na co dzień) | 30 kroków: pomija skan antywirusowy, naprawę systemu (DISM/SFC), czyszczenie starych sterowników, naprawę Windows Update i optymalizację dysku C:; krok prywatności i reklam (bez wstępnej kontroli plików systemowych) wykonuje |
| **Własny** (ty decydujesz) | wykonuje wyłącznie zaznaczone kategorie (lista niżej) — na stronie postępu widzisz tylko je |
| **Narzędzia** | osobna strona z działami **Bezpieczeństwo**, **Programy i uruchamianie** oraz **Tylko podgląd, nic nie zmienia**, uruchamiana niezależnie od czyszczenia |

W trybie **Własnym** zaznaczasz przełącznikami (są przyciski „Zaznacz wszystko” i „Wyczyść”):
1. skan antywirusowy (Windows Defender),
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
3. Reset ustawień proxy
4. Harmonogramy zadań, zadania w tle, priorytety procesora i zarządzanie pamięcią
5. Rozpoznanie typu dysku (HDD/SSD)
6. Rozpoznanie urządzenia (laptop / PC) i plan zasilania (na Windows 11 z potwierdzeniem odczytem)
7. Wyłączenie Fast Startup i dopasowanie pliku stronicowania do ilości RAM
8. Pliki tymczasowe, Downloaded Program Files, Minidump, raporty WER, logi instalatorów, folder Prefetch (tylko HDD) oraz cache GPU we wszystkich profilach użytkowników; jeśli zmienna `TEMP` wskazuje np. cały dysk albo folder profilu, ten folder jest pomijany
9. Sieć i parametry TCP; DNS (Cloudflare/Google) i DNS over HTTPS tylko po zaznaczeniu przed startem
10. Oczyszczanie dysku; dzienniki zdarzeń są kasowane tylko po zaznaczeniu przed startem
11. Sprawdzenie dysku C: przy następnym uruchomieniu (CHKDSK)
12. Zdrowie dysku (SMART) — odczyt stanu nośnika, tylko odczyt
13. Optymalizacja usług systemowych
14. Timer Resolution / HPET (obniżenie latencji)
15. Rejestr systemu; Narrator oraz klawisze trwałe, przełączające i filtrujące są wyłączane tylko po zaznaczeniu przed startem
16. Zbędne aplikacje Windows (według wyboru w oknie „Aplikacje Windows”), aktywne godziny (8–23), procesy w tle i autostart; tylko na dysku HDD także wyłączenie zaplanowanej optymalizacji dysków (`ScheduledDefrag`); automatyczne aktualizacje przeglądarek, Office i Sklepu są wyłączane tylko po zaznaczeniu przed startem
17. Cache przeglądarek i aplikacji
18. Cache Microsoft Teams
19. Cache OneDrive
20. Cache Java / .NET oraz kolejka drukarki (Spooler)
21. Czyszczenie starych sterowników drukarek
22. Usuwanie przestarzałych sterowników PnP
23. Cache Microsoft Store (zatrzymane przy tym usługi zależne są włączane z powrotem)
24. Optymalizacja dostarczania aktualizacji, wyłączenie śledzenia i sugestii, blokowanie reklam i cichych instalacji, wyłączenie historii aktywności, Recall i Copilot oraz wstępne sprawdzenie plików systemowych (SFC)
25. DISM RestoreHealth (naprawa obrazu systemu)
26. SFC — kontrola plików systemowych
27. Oczyszczenie bazy składników (porządki w WinSxS) — gdy system czeka na restart, krok wykrywa to od razu i kończy się wynikiem „Do restartu”
28. Głęboka naprawa i reset Windows Update
29. Optymalizacja Funkcji Windows i logi CBS
30. Trwałe usunięcie folderu `Windows.old` — tylko po zaznaczeniu przed startem
31. Defragmentacja / TRIM dysku C: (dopasowane do typu dysku)
32. Utwardzanie Windows Defender i reguły ASR (Attack Surface Reduction); ochrona chmurowa i wysyłanie próbek tylko po zaznaczeniu przed startem
33. Utwardzanie systemu, kont i protokołów — ochrona LSA/poświadczeń, wyłączenie LLMNR/NetBIOS/WPAD, zabezpieczenie SMB, blokada autoodtwarzania, przywrócenie UAC do najwyższego poziomu, blokada makr Office pobranych z internetu, widoczność rozszerzeń plików
34. Optymalizacja karty graficznej (planowanie sprzętowe, Game DVR), dysku (NTFS), sieci i USB
35. Czujnik pamięci (Storage Sense) i cykliczne zadanie konserwacji — tylko po zaznaczeniu przed startem; niezależnie od zaznaczenia krok wyłącza czyszczenie folderu Pobrane włączone omyłkowo przez starszą wersję
36. Kontrola bezpieczeństwa — audyt persystencji i bezpieczeństwa (tylko raportuje, niczego nie usuwa)
37. Diagnostyka stanu systemu (na laptopach dodatkowo raport kondycji baterii i raport uśpienia, dołączane do raportu końcowego)
38. Finalizacja i raport — zbędne programy startowe, cache ikon/miniatur/czcionek, naprawa Eksploratora Windows, baza WMI (z testem klas WMI) oraz zapis raportu

W oknie programu temperatury nie mają osobnego kroku: statystyki z całego przebiegu (najniższa, najwyższa, średnia) zbiera widżet i trafiają one na ekran podsumowania i do raportu. Dodatkowy, końcowy odczyt temperatur wykonuje tylko silnik uruchamiany z konsoli (bez okna programu).

**Krok 2 (skan Windows Defender)** to skan **szybki** (`MpCmdRun -Scan -ScanType 1`). Defender nie udostępnia procentowego postępu skanu, więc program pokazuje to, co da się zmierzyć: upłynięty czas i ilość danych odczytanych przez `MsMpEng.exe`. Gdy zna czas poprzedniego skanu, dopisuje szacunek „X z ok. Y” i rysuje pasek (maksymalnie 99%), a po przekroczeniu poprzedniego czasu pisze wprost, że skan trwa dłużej niż poprzednio. Czas udanego skanu trwającego co najmniej 2 minuty jest zapamiętywany w pliku `defender_scan_history.txt` w folderze danych programu (wartości spoza zakresu 2 minuty – 48 godzin są ignorowane).

**Krok 5 (rozpoznanie typu dysku)**: na dysku HDD krok kończy się wynikiem „Dysk HDD - hibernacja pozostawiona bez zmian, bo wyłączamy ją tylko na SSD” (to wynik pozytywny, nie pominięcie). Gdy typu nie da się ustalić, program zakłada SSD, wyłącza hibernację i mówi o tym wprost.

**Krok 6 (tryb zasilania, Windows 11)**: program zmienia tryb zasilania przez to samo API, którego używają Ustawienia Windows (`PowerSetActiveOverlayScheme`, osobno dla zasilania z sieci i z baterii), zapasowo przez `powercfg /overlaysetactive`, a dopiero potem przez rejestr, i **odczytuje każdy zapis z powrotem**. Wiersze „Podłączony” / „Na baterii” są pokazywane tylko dla źródeł, których ustawienie potwierdzono. Oba potwierdzone kończą krok komunikatem „Tryb zasilania skonfigurowany i sprawdzony”. Gdy potwierdzone jest tylko jedno, pojawia się żółta uwaga „Tryb zasilania ustawiony tylko częściowo”, a gdy żadne — błąd „Nie udało się ustawić trybu zasilania”. Plan bazowy „Zrównoważony” jest wypisywany tylko wtedy, gdy polecenie zakończyło się powodzeniem. Gałęzie Windows 10 i komputera stacjonarnego bez zmian. Szczegóły (kody i odczyty) są w dzienniku we wpisach `[PowerMode]`.

**Krok 12 (zdrowie dysku)** sprawdza dysk systemowy: zużycie SSD, rezerwę, realokowane i oczekujące sektory, temperaturę, czas pracy i błędy nośnika. Gdy wszystko jest w porządku, w „Uwagach i podpowiedziach” pojawia się zielona karta „Dysk jest w dobrym stanie” z odczytanymi wartościami (w tym z godzinami pracy dysku NVMe). Gdy coś budzi niepokój (m.in. zużycie SSD od 80%, realokowane lub oczekujące sektory, stan „Warning” / „Unhealthy” według Windows, przewidywana awaria), dostajesz osobną uwagę z radą o kopii ważnych plików. Jeśli odczyt się nie uda (np. maszyna wirtualna, kontroler RAID, część dysków USB), pojawia się informacyjna uwaga, która nie psuje wyniku. **Dla dysków HDD** zużycie nośnika jest pomijane (Windows zwraca tam `0`, co nie ma sensu dla dysku talerzowego): zostają sektory, temperatura, czas pracy i błędy, a w „Diagnostyce zdrowia” pole „Zużycie nośnika” pokazuje „nie dotyczy (dysk HDD)”. Gdy odczyt przez Windows Storage zawodzi, a krok SMART podał zużycie, diagnostyka zdrowia (krok 37) korzysta z tego wyniku zamiast pokazywać „n/d”.

**Kroki 24 i 26 (kontrola SFC)**: pasek pokazuje faktyczny procent podawany przez `sfc.exe`. SFC wypisuje postęp porcjami, więc pasek może skakać — to cecha narzędzia. Dopóki SFC nie poda pierwszego procentu, program co 5 sekund pokazuje „Kontrola plików systemowych (SFC) trwa mm:ss…”, a po 3 minutach bez postępu wyjaśnia, że po czyszczeniu po aktualizacjach to bywa długie i nie jest awarią (SFC czeka wtedy na `TiWorker.exe`). Po zakończeniu program rozpoznaje wynik i podaje jeden z komunikatów: „Nie znaleziono uszkodzonych plików systemowych”, „Znaleziono uszkodzone pliki systemowe i naprawiono je”, „SFC znalazł uszkodzone pliki systemowe, których nie udało się naprawić” (w kroku 26 jako błąd z uwagą o lokalizacji `CBS.log`; w kroku 24 jako ostrzeżenie, bo DISM w kroku 25 może to naprawić) albo „SFC nie mógł wykonać kontroli”. Co minutę do dziennika trafia wiersz `[SFC]` ze stanem `sfc.exe` i `TiWorker.exe`.

**Kroki 25 i 27 (DISM)**: w dzienniku wynik DISM nie zawiera klatek paska postępu (zostaje tekst DISM i informacja, ile klatek pominięto), a co minutę pojawia się wiersz `[DISM]` ze stanem `dism.exe`, `DismHost.exe` i `TiWorker.exe`. Analiza składników w kroku „WinSxS” zostawia analogiczne wpisy `[WinSxS]`.

**Krok 27 (porządki w składnikach systemu)**: przed uruchomieniem DISM silnik sprawdza, czy system czeka na restart (plik `WinSxS\pending.xml` albo klucz `RebootPending`). Jeśli tak, krok kończy się od razu wynikiem „Do restartu” (zamiast czekać do 10 minut na DISM), a program proponuje restart komputera.

**Krok 36 (audyt)**: audyt tylko raportuje. Zna 166 publicznych urzędów certyfikacji, więc zgłasza głównie certyfikaty spoza tej listy (np. urzędy państwowe i branżowe albo certyfikat filtrowania ruchu WWW instalowany przez firmę lub szkołę). Znane i zaufane pozycje możesz wyłączyć przyciskiem **„Ignoruj”** na liście (i cofnąć przez „Przywróć”). Ignorowana jest dokładnie ta pozycja; raport i Dziennik nadal pokazują wszystko. **Audyt kont**: flaga „system nie wymaga hasła” sama nie oznacza konta bez hasła, więc dla takiego konta audyt dodatkowo pyta `Get-LocalUser`. Konto Microsoft / Azure AD i konto z datą ustawienia hasła dostają zwykłą linię informacyjną (bez uwagi). Uwaga „Konto bez wymaganego hasła” zostaje tylko dla konta lokalnego, któremu hasła nigdy nie ustawiono. Gdy `Get-LocalUser` jest niedostępny (np. niektóre wydania Server), zostaje dotychczasowa uwaga, a konto lokalne, któremu hasło ustawiono i potem usunięto, nie zostanie oznaczone.

**Krok 38 (baza WMI)**: kolejność to test klas → (gdy zdrowe: bez zmian) → `salvage` → test → celowany `mofcomp` tylko uszkodzonych grup (sieć: `NetAdapterCim*.mof` i `NetTCPIP*.mof`, dyski: `storagewmi*.mof`) → test → pełny reset bazy i rejestracja, **tylko gdy baza jest niespójna** → test. Test jest tylko do odczytu i obejmuje rdzeń (`Win32_OperatingSystem`), sieć (`Get-NetAdapter`, `Get-NetIPAddress`) oraz dyski (`Get-Disk`, `Get-PhysicalDisk`); brak polecenia w systemie to „nie dotyczy”, a nie usterka. „Naprawiono bazę WMI” program pisze wyłącznie przy spójnej bazie i działających klasach. W przeciwnym razie zgłasza „Nie udało się naprawić WMI” (w podsumowaniu „BŁĄD Naprawa WMI”) z podpowiedzią: restart, `sfc /scannow`, ostatecznie `winmgmt /resetrepository` po kopii zapasowej. Po każdym `net stop winmgmt` program sprawdza, czy usługa działa, i w razie potrzeby uruchamia ją ponownie. Szczegóły są w dzienniku (`WMI_REPO_OK`, `WMI_CLASS_OK` oraz wpisy `[WmiProbe]`).

</details>

## Temperatury

**Widżet w pasku bocznym** pokazuje aktualną temperaturę procesora (CPU) i karty graficznej (GPU), odświeżaną co 2 s — także w trakcie czyszczenia. Kolor kropki przy odczycie zależy od progu, a czerwony odczyt delikatnie pulsuje. Progi są osobne dla CPU i GPU, bo ta sama temperatura znaczy co innego (karta graficzna zaczyna zwalniać wcześniej):

| Kolor | CPU | GPU |
|---|---|---|
| zielony | poniżej 65 °C | poniżej 60 °C |
| pomarańczowy | od 65 °C | od 60 °C |
| czerwony | od 80 °C | od 75 °C |

Brak odczytu jest szary. Kliknięcie widżetu wstrzymuje i wznawia odczyt (przycisk „Włącz” nie wstrzymuje go), a w podpowiedzi widać źródło wartości oraz — gdy czegoś brakuje — przyczynę (np. brak uprawnień administratora, nieudane załadowanie biblioteki czujników, brak sterownika PawnIO, procesor wykryty bez udostępnionej temperatury, brak odczytu z karty NVIDIA).

**Maszyny wirtualne** (VMware, VirtualBox, Hyper-V, QEMU/KVM, Xen, Parallels): widżet startuje wyłączony i program nie pyta o PawnIO. Po kliknięciu możesz mimo to spróbować odczytu.

**Skąd pochodzą odczyty** (źródła są sprawdzane po kolei, a każdy odczyt trafia przez test sensowności; wartości spoza zakresu, w tym zerowe i od 125 °C wzwyż, są odrzucane):

- **karta graficzna**: NVML (biblioteka sterownika NVIDIA) → LibreHardwareMonitor (AMD / Intel) → `nvidia-smi`; zintegrowana grafika Radeon (APU) nie ma własnego czujnika, więc pokazuje temperaturę tej samej kostki co procesor,
- **procesor**: LibreHardwareMonitor (Package / Tdie / Tctl) → strefy termiczne ACPI (wartość przybliżona).

Biblioteka LibreHardwareMonitor (przypięta wersja 0.9.6) jest pobierana raz do folderu `%ProgramData%\CLEANER by MAG\Sensors`, w którym zapisywać mogą tylko Administratorzy i SYSTEM. Sumy SHA-256 archiwum i bibliotek DLL są sprawdzane, te drugie tuż przed załadowaniem. Proces pomocniczy działa przez cały czas pracy widżetu.

**Karty NVIDIA i zapasowy `nvidia-smi`.** `nvidia-smi` jest próbowany, gdy brakuje odczytu GPU, a w komputerze jest karta NVIDIA (rozpoznawana z biblioteki czujników albo z nazw kart w systemie), oraz gdy NVML się nie załadował. Dotyczy to także laptopów z przełączaniem grafiki (Intel UHD + NVIDIA, np. MX150), w których NVML bywa załadowany, ale uśpiona karta nie podaje temperatury. Po każdej nieudanej próbie odstęp rośnie (10 s → 30 s → 60 s → 120 s), a sukces wraca do 10 s, więc uśpiona karta nie jest budzona co kilka sekund. `nvidia-smi.exe` jest szukany w `System32`, `NVSMI` oraz w `System32\DriverStore\FileRepository\nv*` (sterowniki DCH; wybierany najnowszy). Komputer bez karty NVIDIA nie uruchamia `nvidia-smi`. Gdy karta NVIDIA jest w systemie, a żaden odczyt nie działa, widżet pisze **„GPU: brak odczytu z karty NVIDIA”** (to usterka odczytu, a nie komputer bez czujnika), a podpowiedź wymienia nazwę karty, powody (brak `nvml.dll`, kod `nvmlInit`, „NVML nie widzi żadnej karty”, kody błędów uchwytu i temperatury, brak `nvidia-smi`, wyjście bez liczby, odczyt z biblioteki czujników) i wskazówkę (sterownik NVIDIA, uśpiona karta w Optimusie). Ta sama informacja trafia do linii diagnostycznej w `system.txt`.

**Zintegrowana karta graficzna — jedna temperatura.** Gdy w komputerze są wyłącznie karty zintegrowane z procesorem (Intel HD / UHD / Iris / Arc w procesorach, AMD „Radeon Graphics”, Vega, 780M i podobne), a żadna z nich nie ma własnego czujnika, GPU leży w tym samym układzie co CPU i osobny odczyt nie istnieje. Program pokazuje wtedy **jedną temperaturę „CPU i GPU”**: w pasku bocznym jedna pozycja na całą szerokość z linijką „Zintegrowana karta graficzna”, w podsumowaniu i w Historii jedna wartość na karcie „Temperatury”, a w dymku jeden wiersz „Procesor i grafika” z jedną legendą progów (65 / 80 °C). Dziennik ma wtedy jeden wiersz „Procesor i zintegrowana karta graficzna (CPU + GPU)”.

Karty program rozpoznaje z **dwóch źródeł**: z listy sprzętu biblioteki LibreHardwareMonitor oraz z nazw kart graficznych podawanych przez system (`Win32_VideoController`). Drugie źródło jest potrzebne, bo biblioteka nie zawsze wymienia zintegrowaną grafikę (np. Intel UHD 620 w procesorach Core 8. generacji, takich jak i5-8250U). Nazwy klasyfikowane są jako zintegrowane, dedykowane (NVIDIA, Intel Arc A / B, Radeon RX / Pro) albo wirtualne (Microsoft Basic Display, Remote Display, Hyper-V, VMware, VirtualBox, Parsec, DisplayLink itp.), a te ostatnie są pomijane. Jedna temperatura jest pokazywana tylko wtedy, gdy jest co najmniej jedna karta zintegrowana i **żadnej** dedykowanej w żadnym ze źródeł. Komputery z kartą dedykowaną, z kartą zintegrowaną i dedykowaną naraz (laptop Intel + NVIDIA) oraz ze zintegrowaną kartą, która ma własny czujnik, pokazują CPU i GPU osobno jak dotąd. Gdy program nie zna sprzętu, niczego nie zgaduje. Starsze wpisy Historii (sprzed 2.1.5) zostają bez zmian i nadal pokazują „GPU niedostępne”. Przy jednej temperaturze odczyt jest zwykle przybliżony (strefy ACPI), a źródło widać w podpowiedzi.

**Procesory AMD Ryzen i sterownik PawnIO.** Na Ryzenach LibreHardwareMonitor czyta temperaturę przez sterownik PawnIO. Gdy go w systemie nie ma, program **najpierw pyta o zgodę** — ale dopiero wtedy, gdy biblioteka czujników działa, a przez kilka kolejnych odczytów (ok. 8 s) brakuje temperatury procesora lub karty graficznej (przy zintegrowanej grafice wystarcza jedna temperatura; przybliżona wartość ze stref ACPI liczy się jako odczyt). Pytanie pojawia się najwyżej raz na uruchomienie, dopóki nie podejmiesz decyzji. Decyzja jest zapisywana w `Tools\PawnIO\consent.txt` w folderze danych.

Po odmowie obok brakującej wartości jest przycisk **„Włącz”** (przy braku miejsca — ikona tarczy), który otwiera to samo pytanie.

Po zgodzie program:

- pobiera oficjalny instalator PawnIO i sprawdza jego skrót SHA256 (także przed odinstalowaniem sterownika),
- instaluje sterownik na czas działania programu i usuwa go po zamknięciu (także po awarii — sprząta następne uruchomienie),
- **nie dotyka** sterownika, jeśli zainstalowałeś go sam.

Bez zgody program działa, ale część temperatur może być niedostępna. Usunięcie `consent.txt` sprawia, że program może zapytać ponownie, a pusty plik `Tools\PawnIO\disabled.txt` wyłącza instalowanie sterownika.

**Karta „Temperatury” w podsumowaniu** to jedna cienka linia: **Temperatury  CPU X  GPU X** (przy zintegrowanej grafice: **CPU i GPU X**) — średnia z całego przebiegu, każda wartość w kolorze progu. Mała ikona „i” na końcu linii (pulsuje tylko do pierwszego najechania) podpowiada, że **po najechaniu na kartę** otwiera się duży dymek ze szczegółami: tabela z trzema kolumnami (**Najniższa, Najwyższa, Średnia**), godziny pomiarów, liczba odczytów, okres pomiarów i legenda kolorów. Dymek ma szerokość karty (legenda zawija się w razie potrzeby do dwóch linii), a w najwęższym oknie wystaje po równo z obu stron. Karta opiera się wyłącznie na pomiarach zebranych w trakcie całego przebiegu — gdy ich nie ma (np. nie udało się odczytać ani temperatury procesora, ani karty graficznej), karty nie ma wcale.

Statystyki są zbierane od startu silnika do końca przebiegu, także w trybie Szybkim i w „Narzędziach”. Przywracanie ich nie liczy. Zapisują się w historii podsumowań oraz w dzienniku (sekcja „Temperatury w trakcie przebiegu”).

## Narzędzia

Dostępne na osobnej stronie „Narzędzia” — w dowolnej chwili, bez czyszczenia systemu. Pozycje są podzielone na trzy działy, a każda ma przycisk z czasownikiem (klikać można cały kafelek).

| Dział | Pozycje |
|---|---|
| **Bezpieczeństwo** | Malwarebytes; AdwCleaner |
| **Programy i uruchamianie** | Aktualizacja programów; Autostart; Odinstalowywanie programów; Aplikacje Windows; Usuwanie pobranych plików |
| **Tylko podgląd, nic nie zmienia** | Podgląd przed czyszczeniem; Zajęte miejsce na dysku |

Po czyszczeniu program może też zaproponować aktualizację programów.

### Aplikacje Windows, programy i pobrane pliki

Okna „Aplikacje Windows” i „Odinstalowywanie programów” mają ten sam rozmiar. Przełączasz się między nimi zakładkami, a kafelek **„Szukaj”** filtruje bieżącą listę.

- **Aplikacje Windows** — włączone zostają, wyłączone są usuwane. „Zapisz” zapamiętuje wybór dla trybów Pełnego i Szybkiego, „Zastosuj teraz” wykonuje go od razu (po potwierdzeniu z listą zmian), a „Przywróć zalecane” włącza wszystkie aplikacje spoza stałej listy programu (także już usunięte), a aplikacje z tej listy wyłącza. Brakującą włączoną aplikację program próbuje zainstalować ponownie, a gdy się nie da, otwiera jej stronę w Sklepie (jeśli tam jest). Usunięcie aplikacji może oznaczać utratę jej danych. „Zdjęcia (OneDrive)” są częścią OneDrive i nie ma ich w Sklepie, więc program uprzedza przed usunięciem, że może nie dać się ich przywrócić. Po nieudanej próbie pokazuje przycisk „Pobierz OneDrive”.
- **Odinstalowywanie programów** — lista z wyszukiwarką. Po potwierdzeniu otwiera się deinstalator wydawcy, a odinstalowany program sam znika z listy. Tam, gdzie nie da się go bezpiecznie uruchomić, jest przycisk „Ustawienia”.
- **Usuwanie pobranych plików** — po potwierdzeniu kasuje narzędzia, instalatory, bibliotekę czujników (także z dawnego folderu w `%LOCALAPPDATA%`) i pobrane aktualizacje. Raporty, historia, ustawienia i zainstalowane programy zostają.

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

- **Malwarebytes** — program pokazuje warunki licencji, pobiera instalator, sprawdza podpis cyfrowy i otwiera go. Instalację, skan i usunięcie wykonujesz sam. Zainstalowany Malwarebytes otwiera się od razu. Wersja bezpłatna/próbna jest tylko do użytku osobistego.
- **AdwCleaner** — pobranie od Malwarebytes, sprawdzenie podpisu i otwarcie okna; umowę, skan i czyszczenie zatwierdzasz sam. W firmie wymaga płatnej licencji.
- Pobrany instalator Malwarebytes i AdwCleaner są pobierane ponownie tylko wtedy, gdy na serwerze jest inna wersja pliku. Okno pobierania pokazuje postęp i prędkość.
- **Aktualizacja programów przez winget** — w czasie szukania pokazuje radar, a po odczytaniu listy tyle kropek, ile znalazł programów. Sprawdza, czy Menedżer pakietów Windows (winget) jest dostępny; jeśli go brakuje (np. na edycjach LTSC), oferuje instalację nieoficjalnym sposobem — pobranie najnowszego wydania bezpośrednio z repozytorium `microsoft/winget-cli` na GitHubie. Następnie wyszukuje dostępne aktualizacje i **pokazuje je na liście do wyboru** (nazwa, ID pakietu, wersja zainstalowana → dostępna; domyślnie wszystkie zaznaczone, z przyciskami „Zaznacz wszystko” i „Odznacz wszystko”). Dopiero po kliknięciu **„Aktualizuj zaznaczone”** program aktualizuje wybrane programy po kolei, każdy osobno, a „Pomiń aktualizację” kończy krok bez ruszania czegokolwiek. Postęp pokazuje numer bieżącego programu i nazwę („k z N”, od 1; w oknie programu np. `1/5`, w nakładce `01/05`), a na końcu jest podsumowanie (zaktualizowano / nie udało się / nie wybrano; „zaktualizowano 0 z 5” oznacza liczbę ukończonych aktualizacji). Każdy program ma własny kafelek (w kolejce → pobieranie → instalowanie → gotowe) z wersją obecną i dostępną oraz paskiem pobierania, w którym procent jest odczytywany z usługi Delivery Optimization (a gdy jest niedostępna — z rozmiaru pobieranego pliku).
  - Jeśli program nie zostanie zaktualizowany, kafelek wyjaśnia dlaczego (np. program jest uruchomiony, brak pasującej aktualizacji, wymagana ręczna reinstalacja albo błąd pobierania).
  - **Licencje**: przy każdym programie jest odnośnik do licencji (z `winget show`) albo informacja, że go brak. Kliknięcie „Aktualizuj zaznaczone” oznacza akceptację warunków zaznaczonych programów; pod przyciskiem jest też odnośnik do warunków Sklepu Microsoft. Pobranie tych informacji wydłuża czas oczekiwania na listę. Umowy źródeł winget są akceptowane już przy sprawdzaniu aktualizacji ([regulamin](REGULAMIN.txt), pkt 3.7.1 b).
  - **Programy przenośne** (np. yt-dlp, FFmpeg) zmienione poza wingetem — np. przez własną samoaktualizację — są aktualizowane po jednorazowej ponownej próbie w trybie wymuszonym; skrót instalatora jest nadal weryfikowany. Jeśli i to się nie uda, program podpowiada zamknięcie aplikacji lub ponowną instalację.
  - **Microsoft Edge WebView2 Runtime**: gdy instalator zakończy się błędem z zakresu `0x80040700`–`0x800407FF`, program czeka 20 s i ponawia próbę raz. Komunikat podaje właściwą nazwę pakietu i kod instalatora oraz radzi restart komputera.
  - Gdy winget nie znajduje żadnej aktualizacji, ekran wyniku pokazuje **„Aktualizacja programów: wszystkie aktualne”** wraz z uwagą informacyjną (nie zmienia ona podsumowania „Wszystko gotowe”).

## Raporty i historia czyszczeń

- Po każdym przebiegu zapisywany jest raport:
  `Dokumenty\CLEANER by MAG\Raporty\Raport_<data>_<godzina>.html` — czytelny, stylizowany raport HTML. Jeśli jego wygenerowanie się nie powiedzie, program automatycznie zapisuje w zamian awaryjną wersję `Raport_<data>_<godzina>.txt`.
- Strona **„Raporty”** w programie pokazuje listę wszystkich zapisanych raportów (data i godzina, rozmiar) z przyciskami „Otwórz”, „Wersja TXT” i „Otwórz folder”. Raport otwiera się w oknie aplikacji; z podglądu można go nadal otworzyć w przeglądarce.
- Raport zawiera m.in.: datę i tryb, czas trwania, ilość zwolnionego miejsca, dane sprzętowe (CPU/GPU/dysk), wersję i build Windows oraz status każdej operacji (`OK` / `SKIP` / `BŁĄD` / `REST` — wymaga restartu). Jeśli krok 36 (audyt) znajdzie pozycje do przejrzenia, ich lista trafia do tego samego raportu, a w programie otwierasz ją przyciskiem „Pokaż listę”.
- Na końcu raportu dołączany jest raport wydajności energetycznej Windows (`powercfg /energy`), generowany dopiero po zakończeniu pracy i przywróceniu oryginalnych ustawień uśpienia/wygaszania ekranu, dzięki czemu odzwierciedla rzeczywisty stan systemu. Gdy polecenie nie utworzy pliku, program ponawia próbę w kolejnych folderach, a jeśli i to się nie uda, dodaje do raportu sekcję zastępczą „Zasilanie” z komunikatami i podstawowymi danymi o planie zasilania. Na laptopach dołączane są też raport kondycji baterii i raport uśpienia.
- Skrót **„Raporty”** w Menu Start prowadzi bezpośrednio do folderu z raportami.
- Silnik nadal generuje historię ostatnich 20 sesji (ile miejsca zwalniano i ile trwało czyszczenie) na podstawie zapisanych raportów.
- **Dziennik** (`.devlog.txt`) otwierasz w programie przyciskiem „Dziennik” w „O programie”. Jest zapisywany podczas czyszczenia, a jego rozmiar jest ograniczony do 1 MB (najstarsze wpisy są przycinane). Zawiera m.in. wpisy silnika, sekcję „Sprawdzanie wersji (GitHub)”, każdą linię konsoli silnika (`[KONSOLA]`, razem z komunikatami cmd.exe), diagnostykę kontroli SFC (`[SFC]`, wiersz co minutę), DISM (`[DISM]` i `[WinSxS]`, wiersz co minutę), skanu Defendera (`[DefenderScan]`), trybu zasilania (`[PowerMode]`) i testu klas WMI (`[WmiProbe]`). Gdy silnik skończy pracę nieoczekiwanie, na końcu dziennika jest kod wyjścia i ostatnie 30 linii konsoli (`[KONSOLA-KONIEC]`), więc przyczynę widać także w paczce zgłoszenia. Znane, nieszkodliwe stany (np. `Invalid property` przy uszkodzonym WMI Storage albo `Invalid namespace` przy BitLockerze w systemie bez BitLockera) są zapisywane jako zwykła informacja, a nie jako `[!] BŁĄD`. Nagłówek dziennika podaje wersję i dokładną kompilację programu.
  - **Zapis bez kolizji z silnikiem**: od startu silnika do jego zakończenia program nie dotyka `.devlog.txt` — własne wpisy (linie konsoli, wpisy zdarzeń) trafiają do pliku pomocniczego `.devlog.txt.gui` i są wstawiane do dziennika zaraz po zakończeniu pracy silnika. Dzięki temu cmd.exe nie traci możliwości otwarcia pliku przekierowania, a linie konsoli nie znikają podczas długich poleceń. W obrębie kroku linie konsoli znajdują się **przed** wpisami silnika z tego kroku (a nie są z nimi przeplecione); kolejność kroków i ich nagłówków jest bez zmian. Gdy dziennik jest zajęty, wpisy zostają w pliku pomocniczym i są wstawiane przy następnej okazji (także po awarii programu).
  - **DISM w dzienniku**: klatki paska postępu są pomijane (zostaje tekst DISM i informacja, ile klatek pominięto).

### Karta „Zwolniono”

Po przebiegu w trybie Pełnym, Szybkim lub Własnym podsumowanie pokazuje kartę **„Zwolniono X GB”** obok karty „Temperatury” (pod kafelkiem „Błędy”). To **suma rozmiaru faktycznie usuniętych plików**: silnik mierzy rozmiar bezpośrednio przed i po każdym usunięciu i sumuje to, co zniknęło, więc pliki zablokowane i nieusunięte się nie liczą. Dla Oczyszczania dysku (`cleanmgr`) i DISM `/StartComponentCleanup`, których celów nie widać, liczony jest przyrost wolnego miejsca w trakcie tej jednej operacji (od 20 MB). Nie liczą się pliki własne programu (LibreHardwareMonitor, raporty) ani końcowe sprzątanie Temp.

- **Szczegóły w Dzienniku**: `[ZWOLNIONO-POZ]` (co ile dało, od 1 MB), `[ZWOLNIONO]` (suma) i `[ZWOLNIONO-NETTO]` (dawna różnica wolnego miejsca).
- **To rozmiar logiczny plików**, nie „rozmiar na dysku”, więc realnie zwolnione miejsce bywa większe. Suma nie jest zmianą zajętości dysku: może pokazać np. 1 GB, gdy wolne miejsce w tym samym czasie spadło, bo Windows tworzy w trakcie przebiegu punkt przywracania i inne dane.
- Gdy silnik nie poda sumy, karta wraca do różnicy wolnego miejsca na dysku systemowym przed i po przebiegu (nigdy poniżej 0). Gdy pomiaru nie ma (Narzędzia, Przywracanie, starsze wpisy historii), karty nie ma, a temperatury zajmują całą szerokość.

### Historia podsumowań

Strona **„Historia”** przechowuje podsumowania zakończonych przebiegów (Pełny, Szybki, Własny i Narzędzia), razem ze statystykami temperatur, zwolnionym miejscem i powiązaniami operacji z uwagami. Przycisk „Pokaż” otwiera wybrane podsumowanie w tym samym widoku co zaraz po przebiegu (tylko do odczytu, z kafelkami filtrującymi listę), a pojedyncze wpisy lub całą historię można usunąć („Wyczyść historię”). Program przechowuje ostatnie 100 wpisów w pliku `Historia_podsumowan.json` w folderze raportów. Usunięcie historii nie kasuje raportów z folderu Dokumenty.

- **Importuj** — wczytuje podsumowania z dziennika (`.txt`), paczki zgłoszenia (`.zip`) lub pliku `podsumowanie.json` (można zaznaczyć kilka plików naraz) i dopisuje je do historii **na stałe**. Zaimportowane wpisy mają inny odcień i ikonę „i”. Podsumowania, które już są w historii, nie są dublowane, a dwa różne przebiegi o tym samym czasie zakończenia nie są traktowane jako duplikat. Jedno znalezione podsumowanie otwiera się od razu. To przydatne m.in. przy analizie zgłoszeń przysłanych przez innych użytkowników.
- **Odtwórz z dziennika** — dopisuje do historii podsumowania zapisane w bieżącym dzienniku, których w niej brakuje. Istniejących wpisów nie zmienia i można go klikać wielokrotnie. Odtworzy tylko tyle, ile jest w dzienniku (dziennik jest przycinany do 1 MB, a starsze wersje programu nie zapisywały w nim podsumowań).
- **Odporność na błędy pliku** — chwilowy błąd odczytu (plik zajęty przez antywirus lub OneDrive) jest ponawiany i nigdy nie powoduje nadpisania historii. Do kopii `.bad` trafia tylko plik z faktycznie uszkodzoną zawartością, a przy starcie poprawne wpisy z takich kopii wracają do historii. Przy migracji program szuka też w starym folderze `%USERPROFILE%\Documents\CLEANER by MAG`.

## Zgłaszanie problemów

Przycisk **„Zgłoś problem”** w pasku bocznym otwiera okno, w którym opisujesz, co poszło nie tak (na którym kroku, co się stało, czego się spodziewałeś) i wybierasz, co dołączyć do zgłoszenia. Pole opisu jest na początku niskie (ok. 3 wierszy, bez paska przewijania) i rośnie razem z tekstem, a na niskich ekranach zawartość okna się przewija, podczas gdy przyciski „Anuluj / Zapisz / Wyślij” są zawsze widoczne. Do wyboru masz:

- **zrzut ekranu okna programu** (z podglądem),
- **własny obrazek (dodatkowo)** — do 3 obrazków (PNG, JPG, BMP, GIF, WEBP), np. zrzut innego okna albo komunikatu o błędzie; miniatury widać w oknie, a „Usuń” czyści wybór. Obrazki dodasz **przyciskiem „Dodaj”**, **przeciągając plik** na okno zgłoszenia albo **wklejając obraz ze schowka** (Ctrl+V w polu opisu, także plik skopiowany w Eksploratorze),
- **dziennik** z ostatniego przebiegu (może zawierać ścieżki plików oraz nazwy programów i urządzeń),
- **podsumowanie wyniku** (dane ekranu wyniku, żeby autor mógł go odtworzyć),
- **informacje o systemie** (wersja i kompilacja programu, wersja Windows, architektura komputera i informacja, czy program działa w emulacji, uprawnienia administratora, tryb ostatniego przebiegu oraz — gdy widżet nie widzi temperatury procesora albo karty NVIDIA — jedna linia diagnostyczna z przyczyną, a także lista kart graficznych widzianych przez system).

Pozycji, których jeszcze nie ma (np. dziennik przed pierwszym przebiegiem), nie da się wybrać. Z zaznaczonych elementów program składa **paczkę ZIP** i zapisuje ją w folderze `Dokumenty\CLEANER by MAG\Zgłoszenia`. Przyciskiem **„Wyślij do autora”** wysyłasz ją bez zakładania konta i bez logowania, opcjonalnie z kontaktem do siebie, jeśli chcesz dostać odpowiedź. Każde zgłoszenie dostaje **sześcioznakowy numer** (np. `AB12CD`), który jest w nazwie pliku ZIP, w notatce w środku i w wiadomości u autora. Zgłoszenia nie trafiają na GitHub.

- **Prywatność**: zgłoszenie nie jest wysyłane automatycznie, tylko po kliknięciu „Wyślij do autora”. Przełącznik **„Ukryj nazwę użytkownika”** (domyślnie włączony) zamienia nazwy profili (także ze spacjami) na `<uzytkownik>`, nazwę komputera na `<komputer>` i ukrywa identyfikator konta (SID). Po jego wyłączeniu okno ostrzega, że nazwa zostanie w paczce, a zrzut ekranu pokazuje to, co widać w oknie. Okno zawiera informację o przetwarzaniu danych (RODO). Zgłoszenia są usuwane najpóźniej po 12 miesiącach (w razie sporu — po jego zakończeniu). Serwer przyjmujący zgłoszenia (Cloudflare) zapisuje adres IP w liczniku limitu nie dłużej niż 2 godziny, a w technicznych logach nie dłużej niż 7 dni. Pełna informacja: pkt 6.5 [regulaminu](REGULAMIN.txt). Kontakt: **cleanerbymag@proton.me**. Raport zapisany w dołączanym dzienniku nie zawiera diagnostyki ani audytu (np. nazw kont i ścieżek plików).
- **Własne obrazki**: program wczytuje obraz i zapisuje go od nowa, więc znikają metadane (m.in. lokalizacja GPS z EXIF) i nazwa pliku źródłowego. **Zawartość obrazka nie jest zmieniana**, więc nazwa użytkownika widoczna na zrzucie nie jest ukrywana — pod listą jest o tym ostrzeżenie. Obrazek po przygotowaniu może mieć do 3 MB (większy jest zmniejszany), plik źródłowy do 60 MB, a całość paczki mieści się w limicie wysyłki 15 MB. GIF-y animowane trafiają jako pierwsza klatka. Obrazki są w paczce jako `obraz_1.png`, `obraz_2.jpg` itd. i są wymienione w notatce. Pliki ponad limit trzech obrazków nie znikają po cichu — program pokazuje, ile pominął.
- **Przeciąganie plików**: program działa jako administrator, a Windows nie pozwala wtedy przeciągać plików z Eksploratora do jego okna. Dlatego program odblokowuje przeciąganie tylko na czas otwartego okna „Zgłoś problem” i wyłącza je po jego zamknięciu. Wklejanie (Ctrl+V) działa zawsze, więc jest pewną drogą, gdyby przeciąganie z jakiegoś powodu nie zadziałało.
- **Wygoda**: niewysłany opis jest zapamiętywany, więc po zamknięciu okna nie musisz pisać go od nowa. Błąd zapisu lub wysyłki kończy się komunikatem, a nie awarią programu.

## Automatyczna aktualizacja

- Program sprawdza w tle, czy w repozytorium [`dineromagiero/CLEANER-by-MAG`](https://github.com/dineromagiero/CLEANER-by-MAG/releases/latest) jest nowsze wydanie. Wskaźnik w lewym dolnym rogu paska bocznego pokazuje stan: łączenie, problem ze sprawdzeniem (z prawdziwą przyczyną), najnowsza wersja albo dostępna aktualizacja.
- **Trzy drogi sprawdzenia**: API GitHuba, strona `github.com/<repo>/releases/latest` (bez API, daje sam numer wersji) i PowerShell (ten sam sposób co silnik: magazyn certyfikatów Windows, proxy systemowe z PAC i logowaniem). Każda ma własny limit czasu (10 s, 6 s i 25 s), a droga, która nie ma szans, jest pomijana.
- **Prawdziwa przyczyna zamiast „Brak połączenia”**: wskaźnik i „O programie” rozróżniają m.in. brak sieci, błąd DNS, przekroczenie czasu (zapora, antywirus, VPN), błąd certyfikatu, limit zapytań GitHuba, brak wydania i awarię serwera GitHuba („GitHub niedostępny · spróbuj później”). Szczegóły każdej próby (a po porażce także wynik sondy sieci: DNS, czas połączenia TCP, wersja TLS i wystawca certyfikatu) trafiają do Dziennika, do sekcji „Sprawdzanie wersji (GitHub)”.
- **Automatyczne ponowienie**: po błędzie serwera, przekroczeniu czasu, braku sieci albo błędzie DNS program sprawdza wersję ponownie sam za 5 minut (najwyżej 3 razy, tylko gdy wskaźnik nadal pokazuje błąd i nic się nie pobiera).
- Gdy jest nowsza wersja, program pyta, czy ją zainstalować. Przy „Tak” pobiera paczkę instalatora, sprawdza sumę SHA-256, zamyka się, uruchamia instalator i startuje ponownie. Gdy zmienił się regulamin, instalator poprosi o jego akceptację. Wybierając „Nie”, możesz zaktualizować później, klikając wskaźnik.
- Po zwykłej aktualizacji (a także po uruchomieniu nowej kompilacji programu) obok numeru wersji pojawia się ikona „Co nowego” — znika po otwarciu okna nowości. Przy świeżej instalacji ikony nie ma, bo nowości są wtedy w oknie powitalnym.
- Po nieudanej instalacji program uruchamia się ponownie i wyjaśnia, co poszło nie tak.
- Pobieranie jest dozwolone wyłącznie z domen `github.com` i `githubusercontent.com`; przekierowania poza GitHub są odrzucane.
- Pobrany plik musi mieć dokładnie zapowiedziany rozmiar. Urwane pobieranie jest odrzucane i nie narusza działającego programu.
- Brak połączenia z internetem nie blokuje działania — sprawdzanie aktualizacji jest po prostu pomijane, a wskaźnik pozwala spróbować ponownie.

## Przywracanie i odinstalowanie

Strona **„Przywracanie”** otwiera się z menu bocznego (wymaga uprawnień administratora). Masz tu trzy osobne czynności:

- **Przywróć wybrane** — zaznaczasz, które z **17 elementów** mają wrócić do stanu sprzed optymalizacji: rejestr, usługi Windows, funkcje opcjonalne, BCD, TCP / RSS, DNS, DoH, plik stronicowania, Defender, SMB, NetBIOS, zasilanie kart sieciowych, plan zasilania i hibernacja, Oczyszczanie dysku, zadania harmonogramu, kopie w tle VSS, aplikacje UWP. Dostępne są „Zaznacz wszystko” i „Wyczyść”, licznik „Wybrano n z 17” oraz potwierdzenie z liczbą wybranych elementów. Zadania harmonogramu wracają do swojego dokładnego stanu sprzed zmian (Włączone/Wyłączone), a nie są masowo włączane.
- **Usuń raporty i historię** — bez odinstalowywania programu.
- **Odinstaluj program całkowicie** — pyta, czy przywrócić ustawienia (domyślnie: „Nie, zostaw zoptymalizowane”) i czy usunąć raporty.

Przywracanie wygląda jak tryb Własny: strona „Postęp” pokazuje „Krok k z N” i listę wybranych elementów, pierścień dochodzi do 100%, a nakładka pokazuje licznik k/N. Ekran wyniku podaje faktyczne liczby (wykonane, pominięte, do restartu, błędy), a pozycje z błędem lub pominięte trafiają do jednej uwagi na element, z pełną listą pod przyciskiem. Elementy, których zmiana zadziała w pełni dopiero po restarcie (rejestr, usługi, funkcje opcjonalne Windows, BCD, plik stronicowania, SMB), liczą się do „Do restartu”, a program proponuje restart. Każdy etap ma limit czasu, więc przywracanie nie zawiesi się na pojedynczej operacji; pozycje, których nie udało się przywrócić w limicie, trafiają na listę z podpowiedzią, jak zrobić to ręcznie. Dziennik tej operacji otwierasz przyciskiem **„Otwórz dziennik”** na ekranie wyniku (zapisuje go też plik `cleaner_mag_revert_log.txt` w folderze TEMP).

Jeśli przywracanie przy odinstalowaniu albo usuwanie raportów nie uda się w całości, program pokazuje uwagi zamiast „Gotowe” i daje czas na ich przeczytanie.

Program odinstalujesz też w „Aplikacje i funkcje” albo skrótem z Menu Start. Odinstalowanie usuwa zadanie „Konserwacja”, pyta o cofnięcie ustawień Czujnika pamięci oraz o usunięcie danych z `%ProgramData%\CLEANER by MAG` (domyślnie zostają). Raporty i zgłoszenia w folderze Dokumenty nie są wtedy ruszane. Programy wyłączone w „Zarządzaniu autostartem” możesz włączyć z powrotem w Menedżerze zadań.

> **Uwaga:** „Przywracanie” nie wyłączy ochrony LSA z blokadą UEFI (`RunAsPPL=1`).

## Bezpieczeństwo i uwagi

- Program wymaga uprawnień administratora i modyfikuje ustawienia systemowe (rejestr, usługi, harmonogram zadań, ustawienia zegara/BCD, plik stronicowania, a po zaznaczeniu także DNS).
- Blok utwardzania bezpieczeństwa (kroki 32–33) zmienia też ustawienia sieciowe (SMB, LLMNR/NetBIOS/WPAD) i UAC — w rzadkich przypadkach (stare drukarki lub udziały sieciowe w lokalnej sieci) może to wymagać ręcznej korekty.
- Narrator i klawisze wyłączone przez starszą wersję nie włączą się same po aktualizacji. Użyj strony „Przywracanie”.
- Starsza wersja mogła włączyć w Czujniku pamięci czyszczenie folderu Pobrane. Tryb Pełny lub Szybki to wyłączy; możesz też sprawdzić to w ustawieniach Windows.
- Jeśli zmienna `TEMP` wskazuje dysk, folder profilu albo inny chroniony folder, program go nie czyści i pokazuje uwagę.
- Kopie tworzone przed aktualizacją (raporty i zgłoszenia) są dostępne tylko dla Administratorów i SYSTEM.
- Ochrona LSA włączona z blokadą UEFI nie zostanie wyłączona przez „Przywracanie”.
- Zadanie `ScheduledDefrag` wyłączone przez starszą wersję nie włączy się samo po aktualizacji. Możesz użyć „Przywracanie” → „Zadania harmonogramu” (przywraca wszystkie zadania z tej grupy).
- Przed pierwszą pełną optymalizacją tworzony jest **punkt przywracania systemu**, a stan kluczowych ustawień jest zapisywany do ewentualnego przywrócenia na stronie „Przywracanie”.
- Tryby Pełny i Szybki **zamykają otwarte okna przeglądarki**. Folder `Windows.old` usuwają tylko wtedy, gdy zaznaczysz to przed startem — trwale, a z nim możliwość powrotu do poprzedniej wersji Windows.
- Odczyt zdrowia dysku (SMART), podgląd przed czyszczeniem i zajęte miejsce są **tylko do odczytu** — niczego nie usuwają ani nie zmieniają w systemie. Zarządzanie autostartem wyłącza programy bez kasowania ich wpisów, więc każdą zmianę można cofnąć. Progi ostrzeżeń SMART są ustawione „na wyczucie” i mogą być jeszcze korygowane na podstawie zgłoszeń.
- Skan Windows Defender (krok 2) jest skanem **szybkim**, a Defender nie podaje procentowego postępu — pasek i szacunek czasu opierają się na poprzednim skanie, więc pierwszy skan nie ma szacunku. Kontrola SFC po czyszczeniu po aktualizacjach potrafi trwać długo, bo czeka na usługę serwisowania Windows (`TiWorker.exe`); to nie jest awaria.
- **Tryb zasilania i naprawa WMI** (kroki 6 i 38) potwierdzają wynik odczytem, więc na komputerach, na których Windows odmawia zmiany (np. zapis do rejestru trybów zasilania) przebieg może kończyć się „z uwagami” zamiast fałszywego „OK”. Naprawa WMI nie resetuje bazy automatycznie, gdy baza jest spójna, a uszkodzone są tylko klasy — wtedy, jeśli celowany `mofcomp` nie pomoże, program zgłosi niepowodzenie i podpowie dalsze kroki (restart, `sfc /scannow`, ostatecznie `winmgmt /resetrepository` po kopii zapasowej).
- Po zakończeniu wszystkich kroków program uruchamia krótką (ok. 10 sekund) diagnostykę wydajności energetycznej Windows (`powercfg /energy`) na potrzeby raportu końcowego — to nieszkodliwy, wyłącznie odczytowy pomiar.
- Odczyt temperatur korzysta z biblioteki LibreHardwareMonitor pobieranej jednorazowo z internetu; jeśli Windows Defender ją zablokuje, widżet podaje przyczynę zamiast pustego pola.
- Na procesorach AMD Ryzen program może, **za Twoją zgodą**, zainstalować na czas działania sterownik **PawnIO** i usunąć go po zamknięciu. Sterownika, który był już w systemie, nie zmienia.
- Nie zaleca się uruchamiania trybów Pełnego i Szybkiego na komputerze firmowym bez zgody administratora.
- Aplikacja nie jest podpisana cyfrowo — Windows SmartScreen lub antywirus może wyświetlić ostrzeżenie przy pierwszym uruchomieniu. Pobieraj ją wyłącznie z oficjalnego repozytorium.
- Zamknij ważne, niezapisane prace przed uruchomieniem — zwłaszcza przed ewentualnym restartem na końcu przebiegu. Zamknięcie okna w trakcie czyszczenia pyta o potwierdzenie, bo przerwanie operacji może zostawić część ustawień w stanie pośrednim.
- Program działa wyłącznie w Windows 10 (od 1809) i 11 — korzysta z narzędzi systemowych (SFC, DISM, PowerShell).

## Wsparcie projektu

Na końcu działania program pyta, czy chcesz postawić autorowi symboliczną kawę (po kliknięciu otwiera się strona w przeglądarce); przycisk „Wesprzyj projekt” jest też dostępny w „O programie”:
👉 [suppi.pl/cleanerbymag](https://suppi.pl/cleanerbymag)

## Licencja

Copyright © 2026 Patryk Magiera. Wszelkie prawa zastrzeżone.

CLEANER by MAG można bezpłatnie pobrać i używać na własne potrzeby, także w działalności zawodowej lub gospodarczej. Bez pisemnej zgody autora nie wolno go sprzedawać, rozpowszechniać, modyfikować ani publikować jako własnego, poza przypadkami, na które zezwala prawo. Program jest udostępniany bezpłatnie, bez zapewnienia, że będzie działał bezbłędnie. Zasady odpowiedzialności określa pkt 4 [regulaminu](REGULAMIN.txt).

Program korzysta m.in. z bibliotek Qt i PySide6 na licencji GNU LGPL v3. Pełne teksty: [LICENSE.txt](LICENSE.txt) i [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Autor

Autor: **MAG** | Wersja: **2.3** (29/12/2026)
