# Zadanie 7: Rzutowania w C++ (Casts) – Arkusz oceny

## Opis zadania
Prawidłowe użycie operatorów rzutowania C++ (`static_cast`, `dynamic_cast`, `const_cast`) zamiast rzutowań w stylu C.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)
- [ ] Brak użycia C-style cast `(Type)x`

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] Funkcja `count_developers()` zlicza obiekty typu `Developer`
- [ ] `count_developers()` zwraca 0 dla wektora bez developerów
- [ ] Funkcja `truncate_to_int()` konwertuje `double` na `int` poprawnie
- [ ] Funkcja `call_legacy_api()` bezpiecznie przekazuje `const char*` do `legacy_print(char*)`
- [ ] `dynamic_cast` zwraca `nullptr` dla niekompatybilnych typów

### 3. Bezpieczeństwo pamięci
- [ ] Brak undefined behavior związanego z rzutowaniami
- [ ] `dynamic_cast` sprawdza typ runtime (safe)
- [ ] Brak dereferencji `nullptr` po `dynamic_cast`
- [ ] Prawidłowe obsługi cast failures

### 4. Modern C++ – Prawidłowe rzutowania
- [ ] `static_cast<int>()` do konwersji `double` na `int`
- [ ] `dynamic_cast<Derived*>()` do sprawdzenia i konwersji typów polimorcznych
- [ ] `const_cast<char*>()` tylko gdy funkcja faktycznie nie modyfikuje danych
- [ ] Zero użycia C-style cast (zmiana wiadomości kompilacji w razie potrzeby)
- [ ] Sprawdzenie wyniku `dynamic_cast<Derived*>()` na `nullptr`

### 5. Zrozumienie operatorów rzutowania
- [ ] `static_cast` – konwersje, których bezpieczeństwo sprawdza kompilator
- [ ] `dynamic_cast` – rzutowania polimorczne z sprawdzeniem runtime
- [ ] `const_cast` – usuwanie `const` tylko gdy celowe i bezpieczne
- [ ] Wiedza, kiedy użyć każdego operatora

### 6. Bezpieczeństwo typów
- [ ] Sprawdzenie wyniku `dynamic_cast` przed użyciem
- [ ] Pętla po wektorze `Employee*` z bezpiecznym `dynamic_cast`
- [ ] `const_cast` używany tylko gdy całkowicie bezpieczny

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Użycie C-style cast, niezdefiniowane zachowanie, dereferencja `nullptr`, kod nie kompiluje się |
| **1 pkt** | Poprawne jedno lub dwa rzutowania, ale użycie C-style cast dla pozostałych |
| **2 pkt** | Poprawne wszystkie trzy rzutowania, ale brak sprawdzenia `nullptr` po `dynamic_cast` |
| **3 pkt** | Wzorcowe użycie `static_cast`, `dynamic_cast`, `const_cast` z prawidłową obsługą błędów |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

Rzutowania:
[ ] static_cast w truncate_to_int()
[ ] dynamic_cast w count_developers()
[ ] Sprawdzenie nullptr po dynamic_cast
[ ] const_cast w call_legacy_api()
[ ] Brak C-style cast

Bezpieczeństwo:
[ ] Prawidłowa obsługa konwersji
[ ] Safe dynamic_cast pattern
[ ] Poprawne const_cast

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
