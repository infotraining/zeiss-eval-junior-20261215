# Zadanie 5: Pisanie testów jednostkowych (Google Test/GTest) – Arkusz oceny

## Opis zadania
Implementacja klasy `BankAccount` oraz pisanie komprehensywnego zestawu testów jednostkowych przy użyciu Google Test framework.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Wszystkie testy kompilują się
- [ ] Testy mogą być uruchamiane
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność implementacji klasy BankAccount
- [ ] Konstruktor przyjmuje początkowe saldo
- [ ] Metoda `deposit(double amount)` poprawnie zwiększa saldo
- 
- [ ][ ] Metoda `withdraw(double amount)` poprawnie zmniejsza saldo Metoda `transfer()` przenosi środki między kontami
- [ ] Metoda `balance()` zwraca aktualne saldo
- [ ] Obsługa błędów: `std::invalid_argument` dla ujemnych kwot
- [ ] Obsługa błędów: `std::runtime_error` dla niewystarczających środków

### 3. Bezpieczeństwo pamięci
- [ ] Brak wycieków pamięci
- [ ] Poprawne zarządzanie zasobami
- [ ] Prawidłowe czyszczenie stanu testów

### 4. Testowanie z GTest
- [ ] Użycie `TEST_F` dla testów z fixture'em
- [ ] Użycie `EXPECT_DOUBLE_EQ` lub `EXPECT_NEAR` dla liczb zmiennoprzecinkowych
- [ ] Użycie `EXPECT_THROW` do testowania wyjątków
- [ ] Prawidłowe sprawdzanie typu wyjątku
- [ ] Testy obejmują happy path (scenariusz pozytywny)
- [ ] Testy obejmują error cases (scenariusze błędów)
- [ ] Testy sprawdzają zachowanie spójności stanu

### 5. Modern C++
- [ ] `const correctness` przy metodzie `balance()`
- [ ] Prawidłowe użycie `double` dla kwot pieniężnych
- [ ] Bezpieczeństwo wyjątków (silna gwarancja)
- [ ] `noexcept` gdzie celowe

### 6. Pokrycie testami
- [ ] Test: wpłata dodatniej kwoty
- [ ] Test: wypłata dodatniej kwoty
- [ ] Test: transfer między kontami
- [ ] Test: wpłata ujemnej kwoty (wyjątek)
- [ ] Test: wypłata ujemnej kwoty (wyjątek)
- [ ] Test: wypłata więcej niż saldo (wyjątek)
- [ ] Test: weryfikacja spójności stanu po wyjątku

### 7. Bezpieczeństwo wyjątków
- [ ] Wyjątek nie zmienia stanu konta
- [ ] Sprawdzenie, czy `balance()` pozostaje niezmieniony po wyjątku

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Testy nie kompilują się, brak sprawdzenia wyjątków, `TEST()` zamiast `TEST_F()`, brak klasy `BankAccount` |
| **1 pkt** | Zwykłe makra `TEST` bez `TEST_F`, brak sprawdzenia wszystkich ścieżek błędów, brak `EXPECT_THROW` |
| **2 pkt** | Poprawne `TEST_F`, ale użycie `EXPECT_EQ` zamiast `EXPECT_DOUBLE_EQ` dla liczb zmiennoprzecinkowych |
| **3 pkt** | Kompletny zestaw `TEST_F`, `EXPECT_DOUBLE_EQ`, `EXPECT_THROW`, weryfikacja spójności stanu po wyjątku |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

Implementacja BankAccount:
[ ] Konstruktor
[ ] deposit()
[ ] withdraw()
[ ] transfer()
[ ] balance()
[ ] Wyjątki (invalid_argument, runtime_error)

Testy:
[ ] TEST_F użyty
[ ] EXPECT_DOUBLE_EQ użyty
[ ] EXPECT_THROW użyty
[ ] Happy path testy
[ ] Error case testy
[ ] Spójność stanu po wyjątku

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
