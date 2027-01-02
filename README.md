# DNET-VISUAL — animowane tapety pulpitu

Darmowy program, który zamienia tapetę pulpitu w animowaną scenę. Działa na Windows i na Macu.
Wydawca: DNET TECHNOLOGIES sp. z o.o.

> **Kod źródłowy programu jest prywatny i nie jest tu publikowany.** To repozytorium służy wyłącznie
> do udostępniania gotowych plików instalacyjnych w zakładce **Releases**.

- Strona programu: https://www.dnet-tech.pl/produkt.html?id=dnet-visual
- Pobieranie: https://github.com/DNETCOSTIT/dnet-visual-beta/releases

## Status: wersja demonstracyjna (alfa)

- Program jest darmowy. Nie wymaga konta ani logowania.
- To wczesna wersja do pokazania i testowania: może zawierać błędy. Udostępniamy ją bez gwarancji,
  w takim stanie, w jakim jest.
- Program nie aktualizuje się sam. Nową wersję pobierasz ze strony programu albo z zakładki Releases.
- Pliki nie mają jeszcze płatnego podpisu wydawcy (Windows) ani certyfikatu Apple (Mac), więc przy
  pierwszym uruchomieniu system pokaże ostrzeżenie. Jak je przejść, opisujemy niżej.
- Wydania w zakładce Releases są oznaczone jako **Pre-release**.

## Co potrafi

**Windows**
- 21 scen w kategoriach Abstrakcja, Kosmos, Techniczne oraz Foto + Wideo. Scena Video Wallpaper odtwarza
  tylko Twoje filmy: program nie ma filmów w zestawie.
- Własne zdjęcia i pętle wideo jako tapeta.
- Kilka monitorów: ta sama scena na każdym ekranie, jedna panorama na wszystkich albo tylko ekran główny.
- Panel zarządzania po polsku i po angielsku, profile wydajności, uruchamianie razem z Windows.
- Ikona przy zegarze: szybki wybór sceny, panel zarządzania, „Zgłoś problem”, „Zamknij tapetę”.

**Mac**
- Animowana tapeta pod ikonami pulpitu; program działa w pasku menu (ikona gwiazdek), nie ma go w Docku.
- Menu: „Wybierz motyw…”, „Następny motyw”, „Wstrzymaj animację”, „Oszczędzaj baterię”,
  „Uruchamiaj po zalogowaniu”, „Zgłoś problem…”, „Zamknij tapetę”.
- Przy kilku monitorach każdy ekran może mieć swój motyw.
- Własne zdjęcia (JPG, PNG, HEIC) i klipy (MP4, MOV, M4V) jako tapeta: w menu „Własne zdjęcia i klipy”,
  a potem w oknie motywów „Własne”.
- Program mówi po polsku albo po angielsku, zależnie od języka systemu.

## Wymagania

| | Windows | Mac |
|---|---|---|
| System | Windows 10 lub 11, 64-bit | macOS 13 lub nowszy |
| Procesor | x64 | Apple (M1 lub nowszy) albo Intel; na żadnym z nich program nie był jeszcze sprawdzany |
| Dodatkowo | Microsoft Edge WebView2 Runtime (w Windows 11 jest wbudowany) | — |
| Miejsce na dysku | około 133 MB, a w czasie instalacji dodatkowo około 97 MB w folderze tymczasowym; każda aktualizacja zostawia kopię poprzedniej wersji (około 135 MB) | — |
| Uprawnienia | bez uprawnień administratora, instalacja dla bieżącego użytkownika; potrzebny .NET jest w instalatorze | — |

## Pobieranie

Pliki dla Windows i dla Maca są w osobnych wydaniach w zakładce
[Releases](https://github.com/DNETCOSTIT/dnet-visual-beta/releases):

- **Windows:** wydanie [2026.12.30.2](https://github.com/DNETCOSTIT/dnet-visual-beta/releases/tag/v2026.12.30.2), plik `DNET-VISUAL-Setup.exe`,
- **Mac:** wydanie [2026.12.30.1](https://github.com/DNETCOSTIT/dnet-visual-beta/releases/tag/v2026.12.30.1), plik `DNET-VISUAL-macOS-2026.12.30.1.dmg`.
  Tej wersji nie sprawdziliśmy jeszcze na żadnym Macu.

Pobieraj program tylko z tej zakładki albo ze strony dnet-tech.pl. Jeśli masz plik z innego miejsca,
nie omijaj ostrzeżeń systemu.

Pliki „Source code (zip)” i „Source code (tar.gz)”, które GitHub sam dodaje do każdego wydania,
zawierają tylko pliki tego repozytorium, czyli opis programu. Nie ma w nich programu ani jego kodu.

## Instalacja na Windows

1. Pobierz `DNET-VISUAL-Setup.exe`. Jeśli chcesz, sprawdź jego sumę SHA-256 (opis niżej).
2. Uruchom pobrany plik.
3. Windows SmartScreen może ostrzec, że nie zna wydawcy. Kliknij **„Więcej informacji”**, a potem
   **„Uruchom mimo to”**.
4. Jeśli na komputerze brakuje składnika Microsoft Edge WebView2 Runtime, zobaczysz okno
   „DNET-VISUAL — brakuje składnika Windows”. Wybierz „Tak”: otworzy się strona Microsoftu, z której
   pobierzesz go bezpłatnie. Zainstaluj go i uruchom instalator DNET-VISUAL ponownie.
5. W oknie instalatora kliknij **„Zainstaluj”**. Folder programu jest stały
   (`%LOCALAPPDATA%\Programs\DNET-VISUAL`) i okno go tylko pokazuje.
6. Poczekaj na koniec. Okno pokazuje postęp; nie zamykaj go. Tapeta może na chwilę zgasnąć.
7. Na końcu zobaczysz „DNET-VISUAL <wersja> działa.”. Panel zarządzania może otworzyć się sam, gdy tapeta
   ruszy. Przycisk **„Otwórz panel”** otworzy go ponownie, a **„Zamknij”** zamyka instalator.
8. Jeśli coś się nie uda, okno pokaże „Nie udało się zainstalować” (przy aktualizacji „Nie udało się
   zaktualizować”) i przyciski „Spróbuj ponownie”, „Pokaż dziennik” i „Zamknij”. Zwykle zmiana jest
   wtedy cofana, a poprzednia wersja zostaje. Gdy okno prosi „Zamknij DNET-VISUAL z zasobnika i ponów
   aktualizację”, zamknij program ikoną przy zegarze i uruchom instalator jeszcze raz. Jeśli instalator
   pokaże wtedy „Masz już DNET-VISUAL” z nową wersją, zmiana nie została cofnięta, a skróty mogą nie
   działać: zgłoś problem przez formularz (sekcja „Zgłoś problem”). Kopia poprzedniej wersji jest wtedy
   w `%LOCALAPPDATA%\Programs\DNET-VISUAL.backups`.
   Inne komunikaty: „Trwa inna aktualizacja” (poczekaj, aż się zakończy), „Ta wersja nie zostanie
   zainstalowana” (na komputerze jest ta sama lub nowsza wersja), „Brakuje składnika Windows” (brak
   Microsoft Edge WebView2 Runtime).

Panel zarządzania otworzysz później:
- dwukrotnym kliknięciem ikony DNET-VISUAL przy zegarze (prawy przycisk myszy otwiera jej menu),
- ze skrótu „DNET-VISUAL” w menu Start albo na pulpicie.

Uruchamianie razem z Windows włączysz w panelu przyciskiem autostartu (napis „Autostart: wł.” albo
„Autostart: wył.”).

Własne filmy (MP4, M4V, WebM, OGV) wrzucaj do folderu `%LOCALAPPDATA%\DNETLiveWallpapers\videos`, a potem
wybierz je w panelu. Zdjęcie wrzuć do tego samego folderu, wybierz scenę Photo Parallax i wpisz pod listą
`user-videos/nazwa.jpg`. Ten folder zostaje przy aktualizacji.

## Instalacja na Macu

**Uwaga: wersji na Maca nie sprawdziliśmy jeszcze na żadnym Macu.** Jeśli coś nie działa, daj nam znać.

1. Pobierz plik `.dmg` przeglądarką.
2. Otwórz go i przeciągnij **DNET-VISUAL** do folderu **Aplikacje**.
3. Otwórz DNET-VISUAL z folderu Aplikacje. Ta wersja nie ma jeszcze certyfikatu Apple, więc macOS
   pokaże ostrzeżenie. Zamknij je, ale nie przenoś programu do Kosza.
4. Otwórz **Ustawienia systemowe → Prywatność i ochrona**, przewiń na dół i przy DNET-VISUAL kliknij
   **„Otwórz mimo to”**. Potwierdź hasłem albo Touch ID. Robisz to raz dla każdej wersji.
5. Program działa w pasku menu (ikona gwiazdek). Stamtąd wybierasz motyw i ustawienia.

Jeśli macOS napisze, że program jest uszkodzony, albo nie pokaże przycisku „Otwórz mimo to”,
nie obchodź zabezpieczeń. Zgłoś to przez formularz (adres niżej).

## Aktualizacja

Program nie aktualizuje się sam i nie sprawdza nowych wersji. Nową wersję pobierzesz ze strony
programu albo z zakładki Releases.

**Windows**
1. Pobierz nowy instalator i uruchom go tak samo jak przy pierwszej instalacji.
2. Okno pokaże zainstalowaną wersję i przycisk „Zaktualizuj do <wersja>”. Ustawienia i autostart
   zostaną zachowane, a poprzednia wersja trafi do kopii zapasowej.
3. Jeśli Twoje filmy lub zdjęcia leżą w folderze programu, przenieś je najpierw do
   `%LOCALAPPDATA%\DNETLiveWallpapers\videos`. Inaczej znikną z programu i zostaną tylko w kopii zapasowej.

Gdy masz już tę samą albo nowszą wersję, instalator tylko o tym poinformuje.

**Mac**
1. W menu programu wybierz „Zamknij tapetę”. Działającego programu macOS nie pozwoli podmienić.
2. Przeciągnij nową wersję do folderu Aplikacje i wybierz „Zastąp”.
3. Otwórz ją. Gdy macOS znów pokaże ostrzeżenie, powtórz krok 4 instalacji.

Ustawienia zostają.

## Odinstalowanie

**Windows**
- **Ustawienia → Aplikacje → DNET-VISUAL → Odinstaluj** albo skrót „Odinstaluj DNET-VISUAL” w menu Start.
- Deinstalator najpierw pyta, czy usunąć program (razem z kopiami poprzednich wersji, skrótami
  i autostartem). Potem osobno pyta, czy usunąć także Twoje ustawienia oraz własne filmy i zdjęcia;
  domyślnie zostają.
- Pliki wrzucone do samego folderu programu (`%LOCALAPPDATA%\Programs\DNET-VISUAL`) deinstalator usuwa
  razem z programem, więc najpierw je skopiuj.
- Deinstalator nie usuwa folderów `DNET-VISUAL.incoming-…` w `%LOCALAPPDATA%\Programs`, które mogą zostać
  po nieudanej instalacji, ani folderu roboczego instalatora `%TEMP%\DNET-VISUAL-instalator`. Możesz je
  usunąć ręcznie.

**Mac**
1. Jeśli włączyłeś „Ustaw kadr także jako tapetę systemu”, wyłącz tę opcję w Ustawieniach programu,
   żeby wróciła Twoja tapeta. Tapetę dynamiczną, wideo albo domyślną może być trzeba wybrać ponownie
   w Ustawieniach systemowych.
2. W menu programu odznacz „Uruchamiaj po zalogowaniu” i wybierz „Zamknij tapetę”.
3. Przenieś DNET-VISUAL z folderu Aplikacje do Kosza.
4. Aby usunąć także ustawienia i dane, w Finderze wybierz **Idź → Idź do folderu…** i przenieś do Kosza
   to, co istnieje:
   - `~/Library/Application Support/pl.dnet-tech.dnet-visual` (dodane przez Ciebie zdjęcia i klipy oraz kadry tapety)
   - `~/Library/Caches/pl.dnet-tech.dnet-visual`
   - `~/Library/Logs/pl.dnet-tech.dnet-visual`
   - `~/Library/WebKit/pl.dnet-tech.dnet-visual`
   - `~/Library/Preferences/pl.dnet-tech.dnet-visual.plist`

## Sprawdzenie sumy SHA-256

Każde wydanie podaje sumę SHA-256 każdego pliku, w opisie albo w pliku `SHA256SUMS.txt`. Policz ją u siebie i porównaj
(wielkość liter nie ma znaczenia).

**Windows** (PowerShell, w folderze z pobranym plikiem):

```powershell
Get-FileHash .\DNET-VISUAL-Setup.exe
```

**Mac** (Terminal, w folderze z pobranym plikiem, np. `cd ~/Downloads`):

```sh
shasum -a 256 DNET-VISUAL-macOS-<wersja>.dmg
```

Zgodna suma oznacza, że plik nie został uszkodzony ani zmieniony po drodze. Nie potwierdza autora,
dlatego pobieraj program tylko z tego repozytorium albo ze strony dnet-tech.pl.

## Prywatność

**Windows**
- Program nie wymaga konta i nie wysyła nam żadnych danych. Ustawienia i dziennik działania zostają
  na Twoim komputerze.
- Dziennik działania nie zapisuje nazw programów, które w danej chwili zasłaniają tapetę.
- „Zgłoś problem” otwiera formularz na stronie dnet-tech.pl w Twojej przeglądarce. Adres zawiera tylko
  nazwę programu i rodzaj zgłoszenia; program nie dołącza wersji, dziennika ani ustawień.
- Jeśli w panelu zamiast pliku wpiszesz adres internetowy filmu lub zdjęcia, program pobierze plik z tej strony.
- Tapetę wyświetla składnik Microsoft WebView2, który działa według zasad Microsoftu i może wysyłać
  mu dane diagnostyczne. Ostrzeżenie SmartScreen to również funkcja Windows.

**Mac**
- Program nie wymaga konta. Sam się nie aktualizuje i nie sprawdza nowych wersji.
- „Zgłoś problem…” niczego nie wysyła: pokazuje całą treść zgłoszenia, którą możesz poprawić,
  skopiować albo zapisać do pliku i dopiero potem wkleić w formularzu na stronie.
- Ustawienia, dodane zdjęcia i klipy oraz dziennik działania zostają na Twoim Macu (foldery wymienione
  w części „Odinstalowanie”).

## Znane ograniczenia

- Brak podpisu wydawcy (Windows) i certyfikatu Apple (Mac): przy pierwszym uruchomieniu system ostrzega,
  a na Macu „Otwórz mimo to” trzeba powtórzyć przy każdej nowej wersji.
- Program nie aktualizuje się sam.
- Windows: kopie poprzednich wersji w `%LOCALAPPDATA%\Programs\DNET-VISUAL.backups` (około 135 MB każda)
  usuwa dopiero deinstalator. Gdy nowa wersja działa, możesz je usunąć ręcznie.
- Windows: przy kilku monitorach na wolnym komputerze instalator może zgłosić błąd „Nowa wersja nie
  potwierdziła uruchomienia tapety.” i zwykle cofa wtedy zmianę. Gdy poprosi o zamknięcie DNET-VISUAL
  z zasobnika, zamknij program ikoną przy zegarze i uruchom instalator ponownie; jeśli pokaże wtedy
  nową wersję jako zainstalowaną, zmiana nie została cofnięta: zgłoś problem przez formularz.
  Obejście: zainstaluj program przy jednym włączonym ekranie, a pozostałe włącz potem.
- Mac: tej wersji nie sprawdziliśmy jeszcze na żadnym Macu. Panoramy jednej sceny na kilku monitorach
  na razie nie ma.

## Zgłoś problem

- Formularz: https://www.dnet-tech.pl/kontakt.html?product=dnet-visual&intent=beta
- W programie: na Windows „Zgłoś problem” w panelu albo w menu ikony przy zegarze; na Macu
  „Zgłoś problem…” w menu programu, a potem „Skopiuj i otwórz formularz”.

Napisz, co kliknąłeś i co się stało, podaj wersję programu i systemu, a jeśli możesz, dołącz zrzut ekranu.

## Kod źródłowy i licencje

Program możesz pobrać i testować za darmo. Kod źródłowy pozostaje prywatny i nie jest publikowany.
Teksty licencji składników dołączonych do programu (m.in. .NET, WebView2 SDK) są w folderze `licencje`
zainstalowanego programu na Windows, a pełny tekst licencji kroju Inter w folderze `assets\fonts`.
Okno instalatora korzysta z bibliotek open source (Rust, Tauri) oraz krojów Inter i Michroma: ich licencje
są w pliku `licencje\Instalator-THIRD-PARTY-NOTICES.txt` zainstalowanego programu, a ten sam plik jest
dołączony do wydań Windows od 2026.12.30.2 w zakładce Releases.

## Kontakt

Formularz: https://www.dnet-tech.pl/kontakt.html?product=dnet-visual&intent=beta ·
e-mail: kontakt@dnet-tech.pl · strona: [dnet-tech.pl](https://www.dnet-tech.pl)

DNET TECHNOLOGIES sp. z o.o. · KRS 0001282960 · NIP 7394043436
