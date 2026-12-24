# Nadziejewo · Hansfelde

Kronika wsi w gminie Czarne, powiat człuchowski. Wydanie z 21 grudnia 2026 r.

## Czytanie

Po rozpakowaniu otwórz `index.html`. Liczba pozycji bibliograficznych wynosi 245. Kronika zawiera reprodukcje w czytelni (47), mapę z punktami i niemieckie streszczenie. Wybierz przypis, żeby przejść do opisu źródła. Przy powiększaniu skanu można sprawdzić, co znajduje się w sąsiednich wierszach.

Osobną opowieść „Po drodze do domu” otwiera plik `opowiesc.html`. Prolog, 28 rozdziałów i epilog liczą łącznie około 5400 słów tekstu głównego. Przy tempie 200 słów na minutę lektura zajmuje około 27 min. To wersja tekstowa. Odtwarzanie nagrania nie jest częścią wydania.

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

## Uzupełnienia z 21 grudnia 2026 r.

Nowe reprodukcje są fragmentami druków. Przypis pod każdą reprodukcją prowadzi do całego dokumentu. Przy relacjach osobistych podano autora i okoliczności powstania. Tropy archiwalne opisane w inwentarzach wymagają sprawdzenia w samych aktach.

- [Progymnasium zu Pr. Friedland, Schuljahr 1891/92](https://kpbc.umk.pl/Content/242982/1765_Programm_des_vollberechtiger_1892_001.pdf#page=8)
- [Königliches Progymnasium zu Pr. Friedland, Ostern 1896](https://kpbc.umk.pl/Content/243521/PDF/1769_Preusich_Friedland_Konigliches_Progymnasium_zu_1896_001.pdf#page=12)
- [Königliches Fürstin-Hedwig-Gymnasium zu Neustettin, Programm Nr. 155](https://kpbc.umk.pl/Content/235393/PDF/1684_Neustettin_programm_1902_001.pdf#page=60)
- [Kościół w Hansfelde, seria 55/907/0/2.2.2.5](https://www.szukajwarchiwach.gov.pl/seria?_Seria_cur=5&_Seria_delta=200&_Seria_id_serii=486231&_Seria_nameofjsp=jednostki&_Seria_resetCur=false&p_p_id=Seria&p_p_lifecycle=0&p_p_mode=view&p_p_state=normal)
- [K.-D. Kreplin, Gemeindeseelenlisten und Ortspläne, Ost-Dok 3](https://www.pommerscher-greif.de/wp-content/uploads/2023/07/Gemeindeseelenlisten.pdf#page=49)
- [Szczeciński Dziennik Wojewódzki, nr 13, poz. 103, 5 VIII 1948 r.](https://jbc.bj.uj.edu.pl/Content/673456/0014_NDIGCZAS038538_106406120.pdf#page=18)
- [Starostwo Powiatowe w Człuchowie, 27/794/0](https://www.szukajwarchiwach.gov.pl/zespol/-/zespol/76960)
- [Gmina wiejska Łoża, 27/804/0](https://www.szukajwarchiwach.gov.pl/zespol/-/zespol/76970)
- [Prezydium Gromadzkiej Rady Narodowej w Wyczechach, 27/772/0](https://www.szukajwarchiwach.gov.pl/web/archiwum-panstwowe-w-koszalinie-oddzial-w-slupsku/zespoly?_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_cur=13&_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_delta=60&_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_resetCur=false&p_p_id=ZespolyWeb_INSTANCE_zEpUTaJhvA5o&p_p_lifecycle=0&p_p_mode=view&p_p_state=normal)
- [„Głos Pomorza”, 13 II 1986 r.](https://bibliotekacyfrowa.eu/Content/3557/Image001.pdf#page=8)
- [Dobiega końca koszenie łąk, „Głos Pomorza”, 12 VI 1987 r.](https://bibliotekacyfrowa.eu/Content/6273/Image001.pdf#page=8)
- [„Głos Czarnego”, 30 III 1994 r.](https://bibliotekacyfrowa.eu/Content/51240/29124.pdf#page=6)
- [„Głos Czarnego”, 26 X 1994 r.](https://bibliotekacyfrowa.eu/Content/27362/29327-0001.pdf#page=7)
- [„Głos Czarnego”, 13 IX 1995 r., s. 6](https://bibliotekacyfrowa.eu/Content/29536/29711-0001.pdf#page=6)
- [„Głos Pomorza”, wydanie z 21–22 X 1989 r.](https://bibliotekacyfrowa.eu/Content/4403/Image0001.pdf#page=11)
- [Więcej światła, „Dziennik Człuchowski”, 14 IX 2001 r.](https://bibliotekacyfrowa.eu/Content/67609/74219.pdf#page=3)
- [Uchwała Rady Miejskiej w Czarnem nr XII/79/07 z 21 XI 2007 r.](https://www.uw.gda.pl/du/2008/Nr_34_08.pdf#page=77)
