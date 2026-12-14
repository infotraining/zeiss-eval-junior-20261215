# Zadanie 11: RAII – Zarządzanie zasobami i gwarancje wyjątków – Arkusz oceny

## Opis zadania
Implementacja wzorca RAII (Resource Acquisition Is Initialization) z bezpieczeństwem wyjątków.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] Konstruktor `ScopeFlagGuard` ustawia `flag` na `true`
- [ ] Destruktor przywraca `flag` na `false`
- [ ] Destruktor wywołuje się nawet gdy rzucony wyjątek
- [ ] `execute_with_guard()` tworzy lokalny `ScopeFlagGuard`
- [ ] `execute_with_guard()` rzuca `std::runtime_error` gdy `shouldThrow == true`
- [ ] Flaga jest przywracana po wyjątku

### 3. Bezpieczeństwo pamięci
- [ ] Brak wycieków zasobów
- [ ] Zasoby są zwalniane nawet przy wyjątku
- [ ] Prawidłowe czyszczenie stanu

### 4. Modern C++ – RAII i bezpieczeństwo wyjątków
- [ ] Inicjalizacja zasobu w konstruktorze
- [ ] Zwalnianie zasobu w destruktorze
- [ ] Blokada kopiowania (`= delete` w copy constructor i copy assignment)
- [ ] Blokada przenoszenia (`= delete` w move constructor i move assignment) - opcjonalne ale zalecane
- [ ] Silna gwarancja wyjątków (flaga jest bezpośrednio przywracana w destruktorze)
- [ ] Destruktor nie rzuca `noexcept` (domyślnie)

### 5. Obsługa wyjątków
- [ ] Flaga jest przywrócona nawet gdy `shouldThrow == true`
- [ ] Wyjątek jest propagowany prawidłowo
- [ ] Brak "ghost exceptions" lub problemów z wyjątkami

### 6. Poprawność wzorca RAII
- [ ] Zasób (flaga) jest przejmowany w konstruktorze
- [ ] Zasób jest zwracany w destruktorze
- [ ] Destruktor zawsze się wykonuje
- [ ] Brak ręcznego zarządzania zasobami

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Flaga pozostaje `true` po rzuceniu wyjątku, destruktor nie jest wywoływany, brak gwarancji RAII |
| **1 pkt** | Działa przy normalnym wyjściu, ale brak zablokowania kopiowania (`= delete`) lub problemy z wyjątkami |
| **2 pkt** | Poprawne RAII, blokada kopiowania, ale drobne problemy z destruktorem przy wyjątku |
| **3 pkt** | Czysta, idiomatyczna implementacja: prawidłowe RAII, blokada kopiowania, bezpieczeństwo wyjątków |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

RAII wzorzec:
[ ] Konstruktor ustawia flagę na true
[ ] Destruktor przywraca flagę na false
[ ] Destruktor wywoła się przy wyjątku
[ ] Zasoby zawsze czyszczone

Bezpieczeństwo:
[ ] Copy constructor = delete
[ ] Copy assignment = delete
[ ] Move operations = delete (opcjonalnie)
[ ] Flaga poprawna po wyjątku

Testowanie:
[ ] Test normalnego wyjścia
[ ] Test wyjścia ze wyjątkiem
[ ] Flaga sprawdzana przed i po

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
