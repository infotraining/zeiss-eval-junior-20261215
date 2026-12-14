# Zadanie 4: Semantyka wartości i referencji (Value/Reference Semantics) – Arkusz oceny

## Opis zadania
Zrozumienie i praktyczne zastosowanie kategorii wartości (lvalue, rvalue) oraz perfect forwarding w C++.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] Struktura `UserProfile` zawiera `username` i `scores`
- [ ] Funkcja `create_profile` tworzy obiekt z podanymi danymi
- [ ] `classify_value_category(int&)` zwraca `ValueCategory::LValue`
- [ ] `classify_value_category(int&&)` zwraca `ValueCategory::RValue`
- [ ] `perfect_forward_test` prawidłowo przekazuje kategorie wartości
- [ ] Template `perfect_forward_test` poprawnie dedukuje typ parametru

### 3. Bezpieczeństwo pamięci
- [ ] Brak wiszących referencji
- [ ] Prawidłowe przekazywanie parametrów (unikanie niezamierzonego kopiowania)
- [ ] `std::move` używany tylko gdzie jest celowy
- [ ] Brak undefined behavior związanego z kategoriami wartości

### 4. Modern C++
- [ ] Użycie `std::move` w `create_profile` do optymalizacji
- [ ] Prawidłowe użycie referencji lvalue (`int&`) i rvalue (`int&&`)
- [ ] Template z perfect forwarding (`std::forward<T>()`)
- [ ] Przeciążenia dla lvalue i rvalue
- [ ] `const correctness` przy parametrach

### 5. Zrozumienie kategorii wartości
- [ ] Poprawne rozumienie różnicy między lvalue i rvalue
- [ ] Wiedza o wpływie kategorii wartości na przeciążanie funkcji
- [ ] Zrozumienie kiedy użyć `std::move` i `std::forward`
- [ ] Optymalizacja przenoszenia danych (elision)

### 6. Perfect Forwarding
- [ ] Template dedukuje typ parametru
- [ ] `std::forward<T>` prawidłowo przekazuje kategorię wartości
- [ ] Parametry zachowują swoją kategorię w łańcuchu wywołań

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Błędne zrozumienie lvalue/rvalue, kod nie kompiluje się, zwraca nieprawidłowe kategorie |
| **1 pkt** | Poprawne przeładowania dla lvalue/rvalue, ale brak użycia `std::move` w `create_profile` lub słabe rozumienie perfect forwarding |
| **2 pkt** | Poprawne `std::move`, proper forwarding, ale drobne nieścisłości w kategoriach wartości lub brakuje template version |
| **3 pkt** | Pełne zrozumienie kategorii wartości, optymalne użycie `std::move`, prawidłowy perfect forwarding z `std::forward` |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

Kategorie wartości:
[ ] Prawidłowe lvalue overload
[ ] Prawidłowe rvalue overload
[ ] Prawidłowy template z perfect forwarding

Move semantyka:
[ ] Użycie std::move w create_profile
[ ] Użycie std::forward w template
[ ] Brak niezamierzonego kopiowania

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
