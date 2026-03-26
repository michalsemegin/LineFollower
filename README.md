# Line Following Robot

Robot autonomiczny śledzący linię, zbudowany na platformie Arduino z wykorzystaniem dwóch czujników IR i biblioteki Adafruit Motor Shield.

## Opis działania

Robot odczytuje wartości z dwóch czujników podczerwieni (IR) umieszczonych po lewej i prawej stronie, na ich podstawie podejmuje decyzje o kierunku jazdy:

| Lewy czujnik | Prawy czujnik | Akcja |
|---|---|---|
| nie wykrywa linii | nie wykrywa linii | jedź prosto |
| wykrywa linię | nie wykrywa linii | skręt w lewo |
| nie wykrywa linii | wykrywa linię | skręt w prawo |
| wykrywa linię | wykrywa linię | zatrzymaj się |

Logika zatrzymania zawiera mechanizm weryfikacji — przy pierwszym wykryciu podwójnej linii robot jedzie jeszcze chwilę do przodu, zanim zatrzyma się ostatecznie.


## Logika skrętu

Skręty są dwuetapowe, co poprawia precyzję śledzenia linii:

- **Pierwsze wykrycie** odchylenia → łagodny skręt (`TURN_SLIGHT_SPEED`) poprzedzony krótkim zatrzymaniem.
- **Kolejne wykrycia** tego samego kierunku → ostry skręt (`TURN_SHARP_SPEED`).

## Wymagania sprzętowe

- Arduino (Uno / Mega lub kompatybilne)
- sterownik silnika ARD SHD L293D
- 4× silnik DC
- 2× czujnik IR (analogowe)
  - Lewy → pin `A2`
  - Prawy → pin `A3`
- Zasilanie (baterie / powerbank)

## Konfiguracja (stałe)

Zachowania robota można dostosować przez edycję parametrów na początku pliku:

```cpp
#define DETECT_LIMIT      50   // Próg wykrycia linii przez czujnik IR
#define FORWARD_SPEED    500   // Prędkość jazdy prosto
#define TURN_SHARP_SPEED 150   // Prędkość ostrego skrętu
#define TURN_SLIGHT_SPEED 120  // Prędkość łagodnego skrętu
#define DELAY_AFTER_TURN 140   // Opóźnienie po skręcie [ms]
#define BEFORE_TURN_DELAY  10  // Opóźnienie przed skrętem [ms]
```

## Debugowanie

Tryb debugowania można włączyć zmieniając parametr na począrku pliku:

```cpp
#define DEBUG_PRINT 1   // 1 = włączony, 0 = wyłączony
```

Dane wysyłane przez Serial mają format:
```
<wartość_lewa>,<wartość_prawa>,<ostatni_kierunek>
```
gdzie kierunek to: `F` (forward), `L` (left), `R` (right), `S` (stop).
