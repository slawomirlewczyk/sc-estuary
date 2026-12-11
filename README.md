# SC Estuary

Skórka Estuary z Kodi 22 (Piers) z jednym dodatkiem: **dowolny folder z dodatku
(np. FanFilm → Filmy → Na czasie) można przypiąć jako wiersz plakatów pod
„Filmy” na ekranie głównym**. Do 20 widżetów, kilka stron listy można połączyć
w jeden widżet.

## Instalacja w Kodi

1. Ustawienia → System → Dodatki → włącz **Nieznane źródła**.
2. Ustawienia → Menedżer plików → **Dodaj źródło** →
   `https://slawomirlewczyk.github.io/sc-estuary/`
   (strona tylko do instalacji z ZIP; samo repozytorium czyta pliki z
   raw.githubusercontent.com, bo Kodi nie odczytuje `.md5` z GitHub Pages)
3. Dodatki → **Zainstaluj z pliku ZIP** → `repository.sc-x.y.z.zip`.
4. Dodatki → **Instaluj z repozytorium** → SC Repository → Skórka → **SC Estuary**.

## Dodanie widżetu

1. Wejdź do folderu w dodatku (np. FanFilm → Filmy → Na czasie).
2. Naciśnij **strzałkę w lewo**, żeby otworzyć menu boczne.
3. W sekcji **Widżety SC** wybierz **Dodaj do widżetów Filmy** →
   **Nowy widżet** i wpisz nazwę (np. „Na czasie”).

### Łączenie stron

Przejdź na stronę 2 tej samej listy i znowu wybierz **Dodaj do widżetów
Filmy** → **Dołącz do: Na czasie**. Obie strony tworzą jeden wiersz, a kafelek
„następna strona” zostaje tylko jeden – na końcu wiersza.

### Ukrywanie zdublowanych filmów

Ustawienia skórki → Menu główne → Filmy → **Ukrywaj zdublowane filmy**.
Film pokazany w widżecie wyżej nie pojawi się w żadnym widżecie niżej
(pierwszeństwo ma kolejność widżetów). Filmy są rozpoznawane po IMDb/TMDb,
a gdy ich brak, po tytule i roku.

### Ukrywanie obejrzanych filmów

Ustawienia skórki → Menu główne → Filmy → **Ukrywaj obejrzane filmy**.
Opcja Kodi „Ukryj obejrzane” działa tylko w oknie listy, nie w widżetach,
dlatego skórka ma własną. Film jest uznany za obejrzany, gdy:

- FanFilm oznacza go w liście (tylko w trybie Trakt – w trybie „lokalnie”
  FanFilm zawsze podaje „nieobejrzany”),
- FanFilm zapisał go lokalnie jako obejrzany (baza `script.module.metahandler`,
  `meta_cache/video_cache.db`),
- został odtworzony w ≥ 85 %
  (`userdata/addon_data/script.sc.widgets/watched.json`),
- jest obejrzany w bibliotece wideo Kodi,
- Kodi zapisało go jako obejrzany pod adresem z dodatku (baza `MyVideos*.db`;
  to te oznaczenia widać w oknie FanFilm, a listy pobierane dla widżetów ich
  nie zawierają).

### Szybkie ładowanie

Widżet od razu pokazuje listę zapamiętaną poprzednio, a nową pobiera w tle
(gdy zapamiętana ma ponad 15 minut, po obejrzeniu filmu, po powrocie z listy
dodatku na ekran główny, po „Odśwież widżety”). Przez pierwsze 2 minuty po
starcie Kodi nic nie jest pobierane w tle (poza ręcznym „Odśwież widżety”),
a widżety są pobierane po kolei z przerwami, żeby Kodi nie przycinało.
Przeładowuje się tylko widżet, który się zmienił.

### Oceny z Filmweb

Ustawienia skórki → Menu główne → Filmy → **Oceny z Filmweb (zapasowo IMDb)**,
a w Ustawieniach skórki → Ogólne → ocena na kafelku ustaw na **Ocena**.
Kafelek pokazuje ocenę Filmweb, a gdy filmu nie da się pewnie dopasować –
ocenę IMDb, a gdy i jej brak – ocenę z dodatku (TMDb).

- Filmweb: nieoficjalne endpointy JSON strony (`/api/v1/live/search`,
  `/film/<id>/info`, `/film/<id>/rating`), 1 zapytanie/s, tylko w tle,
  dopasowanie po tytule i roku (±1); wynik zapamiętany, oceny odświeżane co
  tydzień. Endpointy mogą się zmienić – wtedy zostaje IMDb.
- IMDb: oficjalny zbiór `title.ratings.tsv.gz` (użytek prywatny), czytany w
  locie raz w tygodniu; zapisywane są tylko filmy z widżetów.
- Dane: `userdata/addon_data/script.sc.widgets/ratings.json`.

### Ikony serwisów VOD

Ustawienia skórki → Menu główne → Filmy → **Ikony serwisów VOD (Polska,
TMDb / JustWatch)** i poniżej **Klucz API TMDb** (darmowy: themoviedb.org →
Ustawienia → API; działa klucz v3 albo token v4). W lewym górnym rogu kafelka
pojawiają się logotypy (maks. 3) serwisów, w których film jest dostępny w
Polsce w abonamencie lub za darmo (np. Netflix, Prime Video, Max, Disney+,
SkyShowtime). Wypożyczenie i zakup są pomijane.

- Źródło: TMDb `/movie/<id>/watch/providers`, kraj `PL` (dane JustWatch);
  identyfikator TMDb z dodatku, a gdy go brak – `/find/<imdb>`.
- Pobierane tylko w tle, do 150 filmów na przebieg, wynik sprawdzany ponownie
  co 3 dni.
- Dane: `userdata/addon_data/script.sc.widgets/providers.json`.
- **Testuj klucz API TMDb** (pod polem klucza): sprawdza format klucza,
  połączenie z TMDb (błędy sieci / SSL / HTTP 401), przykładowy film w PL i
  stan zapisanych danych; gdy klucz działa, od razu zleca pobranie ikon w tle.
- Po pobraniu przeładowują się tylko widżety, w których coś się zmieniło.
  Ostatni błąd TMDb (np. zły klucz – HTTP 401) jest w powiadomieniu i w
  **Diagnostyce** (wiersz `VOD icons=…`).

### Obsada w oknie Informacje

Obsada nie jest zapisywana w kafelkach (żeby widżety rysowały się szybko).
Odświeżanie w tle odkłada obsadę z dodatku do
`addon_data/script.sc.widgets/cast/`, a okno **Informacje** ładuje ją dopiero
po otwarciu (osobny wiersz obsady, `plugin://script.sc.widgets/?cast=…`).
Gdy dodatek nie podał obsady, a klucz TMDb jest ustawiony, obsada jest
pobierana z TMDb.

### Sortowanie po ocenie

Ustawienia skórki → Menu główne → Filmy → **Sortuj widżety od najwyższej
oceny**. Kolejność: ocena Filmweb, a gdy jej brak – IMDb, a potem ocena z
dodatku. Filmy bez oceny trafiają na koniec, kafelek „następna strona” zawsze
jest ostatni. Z włączonymi ocenami Filmweb kolejność ustala się w miarę, jak
oceny dochodzą w tle.

### Zarządzanie

**Zarządzaj widżetami Filmy** (menu boczne albo Ustawienia skórki → Menu
główne → Filmy): zmiana nazwy, kolejność, usunięcie ostatniej strony,
usunięcie widżetu, a na górze listy **Odśwież widżety** (czyści pamięć
FanFilm i przeładowuje widżety bez restartu Kodi). Druga pozycja, **Diagnostyka
(obejrzane filmy)**, pokazuje, co o obejrzanych filmach mówi każde źródło
(zapis też w logu Kodi i w `addon_data/script.sc.widgets/diagnostics.txt`). W ustawieniach skórki jest
też **Maksymalna liczba widżetów** (1–20).

Logika widżetów jest w dodatku `script.sc.widgets` (instaluje się razem ze
skórką). Lista widżetów: `userdata/addon_data/script.sc.widgets/widgets.json`.

## Napisy z Napisy24.pl

W repozytorium SC jest też **Napisy24.pl (SC)** (`service.subtitles.napisy24pl.sc`),
kopia wtyczki Napisy24.pl 3.0.7 autorstwa CaTz. Pod nazwą wydania pokazuje czas
trwania i FPS wideo, do którego dopasowano napisy, oraz różnicę względem
odtwarzanego filmu. Napisy o tym samym czasie (±3 s) i FPS (gdy znany) dostają
znaczek dopasowania i trafiają na górę listy. Nagłówek okna napisów pokazuje
tytuł, rok, czas trwania i FPS odtwarzanego filmu.

Instalacja: Dodatki → Instaluj z repozytorium → SC Repository → Napisy →
**Napisy24.pl (SC)**, w jej ustawieniach wpisz login i hasło napisy24.pl;
oryginalną Napisy24.pl najlepiej wyłączyć. Kodi przekazuje wtyczkom tylko języki
z Ustawienia → Odtwarzacz → Język → **Języki pobieranych napisów** – musi tam
być polski. Napiprojekt szuka tylko po sumie kontrolnej pliku, więc ze
strumieniami (np. z FanFilm) nic nie znajduje.

## Budowanie

```
python3 build.py
```

Pakuje `repository.sc/`, `script.sc.widgets/` i `skin.sc.estuary/` do `docs/` (publikowanego przez
GitHub Pages) i generuje `addons.xml`, `addons.xml.md5` i `index.html`.
Przed wydaniem nowej wersji podbij `version` w `skin.sc.estuary/addon.xml`;
Kodi zaktualizuje skórkę automatycznie.

## Licencja

Na podstawie Estuary (phil65, Ichabod Fletchman, Team Kodi) –
CC BY-SA 4.0 / GPL-2.0. Zobacz `skin.sc.estuary/LICENSE.txt`.
