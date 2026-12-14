# Zadanie 9: Algorytmy STL (accumulate, sort, lower_bound) – Arkusz oceny

## Opis zadania
Praktyczne zastosowanie algorytmów STL do operacji na kolekcjach danych.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] `total_in_stock_gross_value()` prawidłowo oblicza wartość brutto
- [ ] Uwzględniany VAT przy obliczaniu wartości brutto
- [ ] Liczy się tylko produkty dostępne (`inStock == true`)
- [ ] `find_product_by_id()` sortuje wektor po `id`
- [ ] `find_product_by_id()` wyszukuje element za pomocą `lower_bound`
- [ ] Zwraca wskaźnik na element lub `nullptr` gdy brak
- [ ] Obsługa wektora pustego

### 3. Bezpieczeństwo pamięci
- [ ] Brak wycieków pamięci
- [ ] Prawidłowe wskaźniki
- [ ] Brak undefined behavior związanego z wyszukiwaniem

### 4. Modern C++ – Algorytmy STL
- [ ] Użycie `std::accumulate()` z initializer `0.0` (nie `0`)
- [ ] Użycie lambda lub funktora do logiki akumulacji
- [ ] Użycie `std::sort()` z komparatorem
- [ ] Użycie `std::lower_bound()` do wyszukiwania
- [ ] `const` correctness przy parametrach

### 5. Precyzja obliczeń
- [ ] Użycie `0.0` zamiast `0` przy accumulate na liczbach zmiennoprzecinkowych
- [ ] Prawidłowy typ akumulatora (double)
- [ ] Poprawne mnożenie (`price * (1.0 + vatRate)`)

### 6. Poprawność algorytmów wyszukiwania
- [ ] `std::sort` sortuje rosnąco po `id`
- [ ] `std::lower_bound` zwraca iterator na pierwszy element >= szukaną wartość
- [ ] Sprawdzenie czy iterator wskazuje na poszukiwany element
- [ ] Obsługa przypadku gdy element nie istnieje

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Błędny typ akumulatora (0 zamiast 0.0 obcinające ułamki), brak sortowania przed lower_bound, niezdefiniowane zachowanie |
| **1 pkt** | Zaimplementowane surowymi pętlami zamiast algorytmów STL |
| **2 pkt** | Użycie algorytmów STL, ale brak sprawdzenia czy `it->id == targetId` po `lower_bound` |
| **3 pkt** | Pełne, poprawne użycie `std::accumulate`, `std::sort` i `std::lower_bound` z prawidłową obsługą |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

total_in_stock_gross_value():
[ ] std::accumulate użyty
[ ] Initializer 0.0 (nie 0)
[ ] Prawidłowe obliczenia VAT
[ ] Filtrowanie inStock == true
[ ] Prawidłowy typ (double)

find_product_by_id():
[ ] std::sort użyty
[ ] std::lower_bound użyty
[ ] Sprawdzenie wyniku lower_bound
[ ] Zwrócenie nullptr gdy brak
[ ] Prawidłowy komparator

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
