# Nadziejewo · Hansfelde

Kronika wsi w gminie Czarne, powiat człuchowski. Wydanie z 20 grudnia 2026 r.

## Czytanie

Po rozpakowaniu otwórz `index.html`. Kronika zawiera 61 źródeł, 28 ilustracji w czytelni, mapę z punktami i niemieckie streszczenie. Wybierz przypis, żeby przejść do opisu źródła. Przy powiększaniu skanu można sprawdzić, co znajduje się w sąsiednich wierszach.

Osobną opowieść „Po drodze do domu” otwiera plik `opowiesc.html`. Prolog, 25 rozdziałów i epilog liczą łącznie około 6170 słów. Przy tempie 180–200 słów na minutę lektura zajmuje 31–34 minuty. To wersja tekstowa. Odtwarzanie nagrania nie jest częścią wydania.

Obie strony, ilustracje i kroje pisma działają lokalnie. Odsyłacze do bibliotek, archiwów i sąsiednich kronik wymagają internetu.

## Publikacja na GitHub Pages

Rozpakuj ZIP. Do głównego katalogu repozytorium `nadziejewo` skopiuj **zawartość** katalogu wydania, łącznie z ukrytym plikiem `.nojekyll`. Plik `index.html` ma leżeć bezpośrednio w katalogu publikacji. Strona działa bez kompilacji. Po włączeniu Pages dla głównego katalogu gałęzi publikacyjnej sprawdź stronę główną, powiększanie mapy i przypis w opowieści.

### Polecenie dla Claude Code

> Przygotuj publikację tej kroniki w repozytorium adamzorib/nadziejewo. Sprawdź bieżący katalog, zdalny adres i lokalne zmiany. Zachowaj pliki niezwiązane z kroniką. Przenieś zawartość rozpakowanego folderu wydania do katalogu głównego repozytorium, zachowując ścieżki względne, podkatalogi i .nojekyll. Uruchom python3 narzedzia/sprawdz.py. Po udanym teście sprawdź różnice, wykonaj commit i wypchnij zmiany. Sprawdź konfigurację Pages oraz działanie obu stron po wdrożeniu.

## Późniejsze poprawki

Edytuj teksty w `index.html` i `opowiesc.html`. Po zmianie faktów sprawdź oba teksty. Kopie redakcyjne `Kronika.md` oraz `Zrodla.csv` powstają z głównej kroniki. Eksport zastępuje te dwie kopie. W katalogu głównym uruchom kolejno

```sh
python3 narzedzia/eksport.py
python3 narzedzia/sprawdz.py
```

Skrypty korzystają ze standardowej biblioteki Pythona 3. Kontrola sprawdza m.in. pliki lokalne, wewnętrzne odsyłacze, spis rozdziałów, ilustracje oraz spójność kopii. Dostępność serwisów zewnętrznych może się zmieniać.

## Źródła i prawa do materiałów

- Widok kościoła w czytelni pochodzi z [fotografii Andrzeja Remusa z 28 maja 2011 r.](https://commons.wikimedia.org/wiki/File:Ko%C5%9Bci%C3%B3%C5%82_w_Nadziejewie.JPG). Zdjęcie zmniejszono i zapisano jako WebP. Ilustracja okładkowa powstała na jej podstawie z pomocą AI. Postać i część otoczenia są wyobrażone. Oba obrazy udostępniono na licencji [CC BY-SA 3.0 PL](https://creativecommons.org/licenses/by-sa/3.0/pl/).
- Pochodzenie pozostałych materiałów podano w podpisach i wykazie źródeł. Przy dalszym wykorzystaniu zachowaj podpisy i sprawdź warunki właściwe dla danego materiału. Licencje krojów pisma znajdują się w katalogu `assets`.
- Wpisy rodzinne w księdze gości i wypowiedzi przytoczone w prasie są relacjami ich autorów. Rozbieżności w datowaniu i granicach jednostek spisowych omówiono przy odpowiednich źródłach.
