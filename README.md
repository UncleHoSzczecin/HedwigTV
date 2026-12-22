# Hedwig TV

Lekki, wielojęzyczny launcher ekranu głównego dla Android TV, napisany od
zera w czystej Javie (bez AndroidX i bibliotek zewnętrznych), z wbudowanym
radiem internetowym i castowaniem.

**Autorzy: Jadwinia i uncleho**

**Aktualna wersja: Hedwig TV 0.33 beta** — przetestowana jako domyślny
ekran główny na SDMC DV8981-KPV (Vectra TV Smart 4K (V2)), łącznie
z testami restartu i przycisku Home. Hedwig TV 0.32 beta działa też na
Play BOX TV 4B (KaonMedia, Android TV 11).

## Rodzina Hedwig

- **Hedwig TV** — sam launcher. Zwykła aplikacja bez usługi dostępności,
  więc instaluje się jak każda inna.
- **Strażnik Hedwig** (po angielsku *Hedwig Guardian*) — opcjonalny dodatek
  na boxy operatorskie, których firmware wymusza własny ekran główny
  (np. Vectra albo Play). Przykrywa launcher operatora Hedwig TV
  i przechwytuje przycisk Home. Na zwykłym boxie ze sklepu nie jest
  potrzebny. Pobierzesz i zainstalujesz go z poziomu Hedwig TV:
  Ustawienia → **Aplikacje Hedwig**.
- **Hedwig Remote** — aplikacja na telefon, która znajduje boxy z Hedwig TV
  w sieci domowej i steruje radiem: stacje, odbiorniki, głośność i stop.
  Też do pobrania z Ustawienia → **Aplikacje Hedwig**.
- **Hedwig Odtwarzacz** (po angielsku *Hedwig Player*) — czyta płyty
  DVD-Video bezpośrednio z napędu USB na boksach, których system płyt nie
  widzi, i podaje film do odtwarzacza VLC. Działa samodzielnie oraz jako
  zakładka Odtwarzacz w launcherze. W wydaniu tego repozytorium jest jego
  wczesna wersja (HedwigDVD.apk); nowsze wersje są w testach beta.
- **Hedwig Telewizja** — wtyczka do launchera: kanały telewizyjne
  z własnej listy M3U w zakładce TV (między Radiem a Odtwarzaczem),
  odtwarzanie w VLC, porządkowanie listy kanałów w ustawieniach.
  W testach beta.

Do rodziny należy też **Hedwig Pilot** — programowy pilot Bluetooth dla
Ubuntu, który steruje boksami z komputera. Mieszka w repozytorium
[Ubuntu-Jadwinia](https://github.com/UncleHoSzczecin/Ubuntu-Jadwinia).

Wszystkie aplikacje rodziny są w pełni samodzielne: żaden program
pomocniczy na komputerze ani innym urządzeniu, żadnych kont, żadnego
śledzenia.

## Możliwości

- Ekran **Dla Ciebie** z ulubionymi aplikacjami (dodawane kaflem **+**)
  i wierszami treści tylko z prawdziwych źródeł — nic wymyślonego:
  biblioteka Kodi (lokalny JSON-RPC), systemowe kanały podglądu
  i „Dokończ oglądanie”. Każda karta nazywa aplikację lub usługę,
  z której pochodzi, a każdy feed można włączyć lub wyłączyć
  w ustawieniach.
- Zakładka **Radio**: stacje radiowe z edytowalnej listy M3U, grane na
  telewizorze albo castowane na odbiorniki Chromecast własnym klientem
  Casta Hedwig. Strumień zawsze da się zatrzymać z ekranu boxa samym
  pilotem — sterowanie nie zależy od tego, czy aplikacja na telefonie
  żyje i czy jest w tej samej sieci.
- Zakładka **Aplikacje** ze wszystkimi aplikacjami TV. Przytrzymanie OK
  na kaflu pozwala go przenieść, zmienić nazwę (tylko wewnątrz Hedwig TV)
  albo dodać do ulubionych. Kolejność jest zapamiętywana.
- **Wyszukiwanie** po nazwach aplikacji i tytułach treści.
- Fokus to niebieska obwódka wokół wybranego kafla, bez powiększania;
  kafle nigdy nie nachodzą na sąsiadów.
- Języki: polski i angielski, za językiem systemu.
- Odinstalowanie Hedwig TV przywraca wcześniejszy ekran główny:
  oryginalny launcher przez cały czas siedzi w systemie nietknięty.

## Instalacja z APK

Pliki APK pobierzesz z
[najnowszego wydania](https://github.com/UncleHoSzczecin/HedwigTV/releases/latest).

1. Zainstaluj **HedwigTV** i ustaw ją jako aplikację ekranu głównego
   (HOME) w ustawieniach systemowych. Play Protect tylko skanuje plik —
   jeśli zapyta, kliknij **Zainstaluj mimo to**. Nie trzeba wyłączać
   Play Protect.
2. Tylko na boxie operatorskim: otwórz w Hedwig TV Ustawienia →
   **Aplikacje Hedwig**, zainstaluj **Strażnika Hedwig** i włącz jego
   usługę dostępności. Na Androidzie 13 i nowszym aplikacja instalowana
   z APK potrzebuje najpierw jednorazowego zezwolenia: ustawienia
   systemowe → Aplikacje → Strażnik Hedwig → menu ⋮ → **Zezwól na
   ustawienia z ograniczeniami**. Potem przełącznik usługi dostępności
   zadziała. To jednorazowe zezwolenie dla jednej aplikacji, w każdej
   chwili do cofnięcia — nie jest to wyłączanie żadnych zabezpieczeń.

Wymagania: Android 8.0 (API 26) lub nowszy. Bez usług Google i bez
Android TV — Hedwig TV działa jako ekran główny także na zwykłych
boxach z Androidem.

## Uwagi

- Hedwig TV to niezależny projekt, niezwiązany z Google, Vectrą, Play
  ani żadnym innym operatorem. Nazwy aplikacji i usług pojawiają się
  tylko po to, by oznaczyć źródło treści na kartach.
- Strażnik przykrywa launcher operatora; niczego nie ubija, nie wyłącza
  ani nie odinstalowuje. Na części firmware'u operatorskiego oryginalny
  launcher może na chwilę błysnąć po naciśnięciu Home, zanim Strażnik
  go przykryje.
- Ruch sieciowy: strumienie radiowe, grafiki z kanałów systemowych,
  Kodi na tym samym urządzeniu oraz połączenie z pilotem na telefonie
  w sieci domowej.

---

## In English

A lightweight, multilingual home-screen launcher for Android TV, written
from scratch in plain Java (no AndroidX, no third-party libraries), with
internet radio and casting built in.

**Authors: Jadwinia & uncleho**

**Current version: Hedwig TV 0.33 beta** — tested as the default home
screen on the SDMC DV8981-KPV (Vectra TV Smart 4K (V2)), including restart
and Home-button tests. Hedwig TV 0.32 beta also runs on the Play BOX TV 4B
(KaonMedia, Android TV 11).

### The Hedwig family

- **Hedwig TV** — the launcher itself. A plain app with no accessibility
  service, so it installs like any other app.
- **Hedwig Guardian** (Polish: *Strażnik Hedwig*) — an optional add-on for
  operator boxes whose firmware keeps forcing its own home screen back
  (for example Vectra or Play boxes). It covers the operator launcher with
  Hedwig TV and intercepts the Home button. On a regular box from a shop
  you do not need it. Download and install it from inside Hedwig TV:
  Settings → **Hedwig apps**.
- **Hedwig Remote** — a phone app that finds Hedwig TV boxes on your home
  network and controls the radio: stations, receivers, volume and stop.
  Also downloadable from Settings → **Hedwig apps**.
- **Hedwig Player** (Polish: *Hedwig Odtwarzacz*) — reads DVD-Video discs
  directly from a USB drive on boxes whose system cannot see the discs,
  and serves the film to the VLC player. Works on its own and as the
  Player tab inside the launcher. This repository's release carries its
  early version (HedwigDVD.apk); newer versions are in beta testing.
- **Hedwig Telewizja** — a launcher plugin: TV channels from your own M3U
  list in a TV tab (between Radio and the Player), playback in VLC,
  channel-list editing in settings. In beta testing.

The family also includes **Hedwig Pilot** — a Bluetooth software remote
for Ubuntu that controls the boxes from a computer. It lives in the
[Ubuntu-Jadwinia](https://github.com/UncleHoSzczecin/Ubuntu-Jadwinia)
repository.

All the family's apps are fully self-contained: no helper program on
a computer or another device, no accounts, no tracking.

### Features

- **For You** home screen with your favourite apps (added with the **+**
  tile) and content rows from real sources only — nothing invented:
  your Kodi library (local JSON-RPC), system preview channels and
  Watch Next. Every card names the app or service it comes from, and
  every feed can be switched on or off in settings.
- **Radio** tab: internet radio stations from an editable M3U list, played
  on the TV or cast to Chromecast receivers with Hedwig's own Cast client.
  A stream can always be stopped from the box screen with the remote —
  control does not depend on the phone app being alive or on the same
  network.
- **Apps** tab with every installed TV app. Long-press OK on a tile to
  move it, rename it (inside Hedwig TV only) or add it to your favourites.
  The order is remembered.
- **Search** over app names and content titles.
- Focus is a blue frame around the selected tile — no scaling, tiles never
  overlap their neighbours.
- Multilingual: English and Polish, following the system language.
- Uninstalling Hedwig TV restores the previous home screen: the original
  launcher stays untouched in the system the whole time.

### Installing from APK

Download the APK files from the
[latest release](https://github.com/UncleHoSzczecin/HedwigTV/releases/latest).

1. Install **HedwigTV** and set it as the HOME app in system settings.
   Play Protect only scans the file — if it asks, tap **Install anyway**.
   You do not need to switch Play Protect off.
2. Only on an operator box: open Hedwig TV Settings → **Hedwig apps** and
   install **Hedwig Guardian**, then enable its accessibility service.
   On Android 13 and newer, an app installed from an APK first needs a
   one-time permission: system Settings → Apps → Hedwig Guardian →
   ⋮ menu → **Allow restricted settings**. After that the accessibility
   switch works. This is a one-time, per-app permission you can revoke
   at any moment — it is not switching any protection off.

Requirements: Android 8.0 (API 26) or newer. No Google services and no
Android TV required — Hedwig TV also works as a home screen on plain
Android boxes.

### Notes

- Hedwig TV is an independent project, not affiliated with Google,
  Vectra, Play or any other operator. App and service names appear only
  to identify the source of content shown on cards.
- The Guardian covers the operator launcher; it does not kill, disable
  or uninstall anything. On some operator firmware the original launcher
  may flash briefly after pressing Home before the Guardian covers it.
- Network traffic: radio streams, poster images from system channels,
  Kodi on the same device, and the phone-remote connection on your home
  network.
