# Zadanie 2: Smart Pointers (std::unique_ptr i std::weak_ptr) – Arkusz oceny

## Opis zadania
Implementacja bezpiecznego zarządzania pamięcią przy użyciu inteligentnych wskaźników oraz rozwiązanie problemu cyklicznej referencji.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] Klasa `PacketBuffer` alokuje tablicę `uint8_t` o podanym rozmiarze
- [ ] Metoda `size()` zwraca poprawny rozmiar bufora
- [ ] Metoda `release_buffer()` przekazuje własność i zeruje rozmiar
- [ ] `NodeB::has_valid_prev()` zwraca `true` gdy `NodeA` istnieje
- [ ] `NodeB::has_valid_prev()` zwraca `false` gdy `NodeA` został zniszczony

### 3. Bezpieczeństwo pamięci
- [ ] Brak wycieków pamięci (sprawdzenie przez sanitizer)
- [ ] Brak podwójnego zwalniania pamięci (double free)
- [ ] Brak dostępu do wiszących wskaźników
- [ ] Prawidłowe zarządzanie cyklem życia obiektów
- [ ] Tablica zerowana po `release_buffer()`

### 4. Modern C++
- [ ] Użycie `std::unique_ptr<T[]>` zamiast surowego wskaźnika `new T[]`
- [ ] Użycie `std::weak_ptr` do rozwiązania cyklicznej referencji
- [ ] Użycie `std::move` przy `release_buffer()`
- [ ] Użycie `.lock()` i `.expired()` na `weak_ptr`
- [ ] `const correctness` przy `size()` i `has_valid_prev()`

### 5. Bezpieczeństwo wyjątków
- [ ] Konstruktory mogą rzucać `std::bad_alloc` (obsługa wystarczająca)
- [ ] Destruktory nie rzucają wyjątków
- [ ] Obsługa wyczerpania pamięci

### 6. Poprawne użycie smart pointerów
- [ ] `unique_ptr` gwarantuje wyłączną własność
- [ ] `weak_ptr` nie przedłuża czasu życia obiektu
- [ ] Brak ręcznego `delete` lub `new`
- [ ] Prawidłowy transfer własności przez `std::move`

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Wycieki pamięci, błędy kompilacji, użycie surowych wskaźników z `new`/`delete` bez smart pointerów |
| **1 pkt** | Poprawne użycie `unique_ptr<T[]>`, ale brak rozwiązania cyklu referencji `weak_ptr` |
| **2 pkt** | Poprawne oba elementy, ale brak zerowania rozmiaru po `release_buffer()` lub brak sprawdzenia `.expired()` |
| **3 pkt** | Pełna, bezpieczna implementacja: `unique_ptr`, `weak_ptr`, `std::move`, prawidłowe `.expired()`/`.lock()` |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

Sanitizer (memory leak test):
[ ] Bez wycieków
[ ] Wycieki zdetektowane

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
