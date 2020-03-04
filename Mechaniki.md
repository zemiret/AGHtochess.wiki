Polecam obejrzeć jakieś guidy na yt do każdej z gier (dota autochess, tft,
hearthstone battlegrounds)

# Do przemyślenia
 - przebieg tur gry (ustawianie -> walka -> ustawianie czy może coś innego)
 - sklep
   - poziomy
   - jednoski
 - jednostki
   - poziomy
   - rzadkość
   - różnorodność
   - cechy (atak, obrona itp.)
   - przynależność do klas
 - waluta
 - quizy
 
# typowe rozwiązania
 - przebieg tur
   - naprzemienne kupowanie/ustawianie i walki
   - w autochess i tft są też tury przeciw creepom (bot)
 - jednoski
   - kupowane za pieniążki
   - można sprzedawać
  - ograniczenie liczby na planszy ze względu na poziom gracza w grze
  - mogą przebywać na ławeczce
  - 3 takie same jednoski zmianiają się w jedną na wyższym poziomie
  - jednostki należą do klas (za kilka jednostek z tej samej klasy są bonusy)
  - jednostki mają różną rzadność, im rzadsza tym potrzebny wyższy poziom
 - pieniążki
   - po grze
   - dodatkowe pieniążki za wygraną
   - dodatkowe pieniążki za win streak/lose streak
 - przedmioty
   - wypadają z dodatkowych rund z creepami
   - można łączyć ze sobą w lepsze
   - nakłada się je na jednostkę
 - poziomy gracza
   - exp po grze
   - exp za pieniążki
  - wyższy poziom odblokowuje nowe jednostki w sklepie
   - wyższy poziom zmienia rozkład prawdopodobieństwa jednostek w sklepie
  - wyższy poziom pozwala na więcej jednostek na planszy
 - sklep
   - w sklepie są jednostki (kilka losowych)
   - co rundę lub za kilka pieniążków pula się odświeża
   - sklep jest dostępny cały czas lub tylko podczas tury ustawiania (zależnie od
    gry)
 
 # Luźne sugestie Grzegorza
  - kradniemy pomysły z innych gier
  - dodajemy fazę quizu po walcę, przed ustawianiem
    - wygrani mają  jakieś ułatwienie, np:
      - wygrani mają 2 pytania zamiast 1
      - wygrani mają 2 odpowiedzi zamiast 4
    - za poprawną odpowiedź są pieniążki
    - wszyskie pieniążki wymagają odpowiadania na pytania (oprócz początkowych)
  - reszta w miarę podobnie, za win/lose streaki podobne bonusy quizowe
  - kupujemy za pieniązki
  - 3 jednostki się ulepszają
  - jakieś synergie, może związane z nauką (w stylu: engineer, data scientist, mathematician)
  - jednostki mają:
    - życie
    - armor
    - celność
    - obrażenia
    - zasięg

# ROZWIĄZANIA 
## 3 Fazy w grze:
1. Sklep
2. Walka 
3. Pytania

* Krótki czas na fazy gry
* liczymy rundy

## Waluta:
* ECTS
* fun możliwość: base jako -15, a nie 0

## Quizy:
* za odp. dostajesz ECTS

* odpowiadasz dobrze: +kilka ECTS
* odpowiadasz źle: 0
* nie odpowiadasz: jakiś default (+1) ECTS

## Jednostki:
* kupujesz jednostki za ECTS

**Typy jednostek:**

Mamy atrybuty + typ magic / normal
Rodzaj jednostki := Dany atrybut ma najwyższa wartość
* attack
* defense
* magic res
* crit chance
* attack speed (?)
* HP
* range (za strzelanie poza range, - do ataku)

## Store:
* totalnie randomowo losowane jednostki

Jak zostanie czasu: 
* możliwość sprzedawania jednostek
* im wyższa runda - tym mocniejsze jednostki

## Przebieg walki:
* strzał na backend - dostajesz odpowiedź z przebiegiem walki
* wypisujesz to, co wyszło stamtąd

## Rozliczanie
* -HP na podstawie tego, ile przeciwnik miał jednostek

## PODZIAŁ OSÓB (zupełnie luźno)
Dzień 1:
Pair-programming:
2 pary FE
2 pary BE

Dzień 2 (maybe):
1 - "prosty" frontend dookoła
2 - frontend samej gry
2/3 - backend
1 - osoba od assetów
1 - dogrywanie mechaniki
