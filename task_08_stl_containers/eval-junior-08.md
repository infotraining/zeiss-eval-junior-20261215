# Zadanie 8: Kontenery STL i bezpieczeństwo iteratorów – Arkusz oceny

## Opis zadania
Bezpieczna praca z kontenerami STL, obsługa iteratorów oraz użycie algorytmów STL.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] `remove_even_numbers()` usuwa wszystkie liczby parzyste
- [ ] `remove_even_numbers()` zachowuje liczby nieparzyste w tej samej kolejności
- [ ] `count_word_frequencies()` zwraca mapę z częstościami słów
- [ ] `count_word_frequencies()` zwraca pusty map dla wektora pustego
- [ ] `move_value_range_to()` przenosi elementy z zakresu
- [ ] `move_value_range_to()` usuwa przeniesione elementy ze źródła
- [ ] Prawidłowe obsługi granic zakresu [value_from, value_to]

### 3. Bezpieczeństwo pamięci
- [ ] Brak unieważnienia iteratorów (iterator invalidation)
- [ ] Brak undefined behavior przy modyfikacji kontenera podczas iteracji
- [ ] Poprawne usuwanie elementów z wektora
- [ ] Brak wycieków pamięci
- [ ] Prawidłowe użycie zakresu [value_from, value_to]

### 4. Modern C++
- [ ] Użycie `std::remove_if()` + `erase()` (erase-remove idiom)
- [ ] Użycie `std::unordered_map` do liczenia częstości
- [ ] Prawidłowe użycie operatora `[]` w mapach
- [ ] Użycie `std::sort`, `std::lower_bound`, `std::upper_bound` gdzie celowe
- [ ] Użycie `std::move` do przenoszenia elementów między wektorami
- [ ] `const` correctness przy parametrach

### 5. Efektywność algorytmów
- [ ] `remove_even_numbers()` rozwiązany idiomatycznie (erase-remove lub pętla z erase)
- [ ] `count_word_frequencies()` z użyciem `unordered_map` O(1) avg dla dostępu
- [ ] `move_value_range_to()` z użyciem `lower_bound`/`upper_bound` lub `std::move`
- [ ] Unikanie zbędnego kopiowania

### 6. Bezpieczeństwo iteratorów
- [ ] Niezmienni iteratorów podczas modyfikacji kontenera
- [ ] Prawidłowy pattern dla usuwania z wektora
- [ ] Obsługa emptyści kontenerów

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Błąd unieważnienia iteratorów (UB przy iteracji i usuwaniu), code nie kompiluje się |
| **1 pkt** | Poprawne zliczanie słów, ale nieoptymalne lub błędne usuwanie z wektora |
| **2 pkt** | Poprawne usuwanie i liczenie, ale nieoptymalne lub bez użycia algorytmów STL |
| **3 pkt** | Idiomatyczne `std::remove_if` + `erase`, prawidłowe `unordered_map`, `lower_bound`/`upper_bound` lub `std::move` |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

remove_even_numbers():
[ ] Usuwa liczby parzyste
[ ] Bezpieczeństwo iteratorów
[ ] Użyte erase-remove idiom lub pętla z erase()

count_word_frequencies():
[ ] Poprawne zliczanie słów
[ ] unordered_map zwrócone
[ ] Obsługa wektora pustego

move_value_range_to():
[ ] Prawidłowy zakres [value_from, value_to]
[ ] Elementy przeniesione do destination
[ ] Elementy usunięte ze source
[ ] Użycie lower_bound/upper_bound lub std::move

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
