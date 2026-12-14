# Zadanie 1: Polimorfizm i wirtualny destruktor – Arkusz oceny

## Opis zadania
Implementacja hierarchii klas reprezentujących figury geometryczne z wykorzystaniem wirtualnych metod i destruktorów.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] Abstrakcyjna klasa `Shape` z czystą wirtualną metodą `area()`
- [ ] Klasa `Circle` z poprawnym wzorem na pole (πr²)
- [ ] Klasa `Rectangle` z poprawnym wzorem na pole (width × height)
- [ ] Funkcja `total_area()` sumuje pola wszystkich figur w wektorze
- [ ] Obsługa wektora pustego (zwraca 0.0)

### 3. Bezpieczeństwo pamięci
- [ ] Wirtualny destruktor w klasie `Shape` (unikanie wycieków pamięci)
- [ ] Brak podwójnego zwalniania pamięci (double free)
- [ ] Brak wiszących wskaźników (dangling pointers)
- [ ] Poprawne użycie `std::unique_ptr` w wektorze

### 4. Modern C++
- [ ] Użycie `override` w klasach pochodnych
- [ ] `const` correctness (`const` przy `area()`, `const` przy parametrach metod)
- [ ] Użycie `std::unique_ptr` zamiast surowych wskaźników
- [ ] Inicjalizacja członków (member initialization)

### 5. Bezpieczeństwo wyjątków
- [ ] Destruktory nie rzucają wyjątków
- [ ] Obsługa błędnych danych wejściowych (np. ujemne promienie)

### 6. Testowanie
- [ ] Testy sprawdzają poprawne obliczanie pola dla koła
- [ ] Testy sprawdzają poprawne obliczanie pola dla prostokąta
- [ ] Testy sprawdzają sumę pól dla wektora figur
- [ ] Testy sprawdzają przypadek wektora pustego

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Kod nie kompiluje się lub zawiera krytyczne błędy (brak wirtualnego destruktora, wycieki pamięci, brak implementacji `area()`) |
| **1 pkt** | Działające klasy, ale brak `override`, brak `const` przy `area()` lub brak wirtualnego destruktora |
| **2 pkt** | Poprawna implementacja z wirtualnym destruktorem, ale brak pełnego Modern C++ (np. brak `std::unique_ptr` lub słabsza obsługa const) |
| **3 pkt** | Pełna, idiomatyczna implementacja Modern C++: `override`, `const correctness`, `std::unique_ptr`, bezpieczna obsługa `nullptr` |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / 2

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
