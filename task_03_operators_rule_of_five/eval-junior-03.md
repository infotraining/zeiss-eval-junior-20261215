# Zadanie 3: Klasy, operatory i Reguła Pięciu (Rule of Five) – Arkusz oceny

## Opis zadania
Implementacja klasy zarządzającej dynamiczną tablicą z pełnym zestawem specjalnych funkcji członkowskich (Reguła Pięciu).

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] Konstruktor `IntArray(size_t size)` alokuje tablicę i zeruje
- [ ] Operator indeksowania `[]` zwraca prawidłowy element
- [ ] Operator porównania `==` sprawdza równość zawartości
- [ ] Konstruktor kopiujący tworzy głęboką kopię
- [ ] Operator przypisania (kopiujący) tworzy głęboką kopię
- [ ] Konstruktor przenoszący przenosi własność
- [ ] Operator przypisania (przenoszący) przenosi własność

### 3. Bezpieczeństwo pamięci
- [ ] Brak podwójnego zwalniania pamięci (double free)
- [ ] Brak wycieków pamięci
- [ ] Brak dostępu poza tablicę
- [ ] Ochrona przed samoprzypisaniem (`this == &other`)
- [ ] Prawidłowe czyszczenie starej pamięci przy przypisaniu

### 4. Modern C++
- [ ] Pełna Reguła Pięciu: destruktor, copy constructor, copy assignment, move constructor, move assignment
- [ ] `const correctness` (np. `operator[]` i `operator==` są `const`)
- [ ] `noexcept` przy operacjach przenoszenia
- [ ] `explicit` dla konstruktora przy `size_t`
- [ ] Prawidłowe użycie `std::move` wewnątrz move operations

### 5. Bezpieczeństwo wyjątków
- [ ] Konstruktor nie modyfikuje stanu przy wyjątku `std::bad_alloc`
- [ ] Operator przypisania (kopiujący) spełnia silną gwarancję wyjątków
- [ ] Move operations nie rzucają wyjątków (lub są `noexcept`)

### 6. Poprawność Reguły Pięciu
- [ ] Destruktor zwalnia pamięć
- [ ] Copy constructor inicjalizuje nową tablicę
- [ ] Copy assignment unika samoprzypisania i czyszcze starej pamięci
- [ ] Move constructor przekazuje własność
- [ ] Move assignment czyści starą pamięć i przejmuje nową

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Double free, wycieki pamięci, płytka kopia, kod nie kompiluje się |
| **1 pkt** | Zaimplementowana tylko Reguła Trzech (destruktor + copy constructor + copy assignment), brak move semantics |
| **2 pkt** | Poprawna Reguła Pięciu, ale brak ochrony przed samoprzypisaniem lub brak `noexcept` przy move operations |
| **3 pkt** | Pełna, idiomatyczna implementacja: Reguła Pięciu, `const correctness`, `noexcept`, ochrona przed samoprzypisaniem |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

Reguła Pięciu:
[ ] Destruktor        [ ] Copy constructor   [ ] Copy assignment
[ ] Move constructor  [ ] Move assignment

Bezpieczeństwo:
[ ] Ochrona przed samoprzypisaniem
[ ] Brak wycieków pamięci
[ ] Const correctness

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
