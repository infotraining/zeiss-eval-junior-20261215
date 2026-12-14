# Zadanie 6: Callbacki i wyrażenia lambda – Arkusz oceny

## Opis zadania
Implementacja filtrowania danych za pomocą wyrażeń lambda oraz stworzenie systemu zdarzeń z callbackami.

## Wymagania do sprawdzenia (umiejektności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] Funkcja `filter_above_threshold` zwraca elementy > threshold
- [ ] Funkcja `filter_above_threshold` zwraca pusty wektor gdy brak elementów
- [ ] Lambda w `filter_above_threshold` przechwytuje `threshold` przez wartość
- [ ] `EventDispatcher::subscribe()` rejestruje callback
- [ ] `EventDispatcher::emit()` wywoła wszystkie callbacki w kolejności rejestracji
- [ ] `emit()` przekazuje prawidłowy `eventCode` każdemu callbackowi

### 3. Bezpieczeństwo pamięci
- [ ] Brak wiszących referencji w lambdach (przechwycenie przez wartość gdzie trzeba)
- [ ] Callbacki są wywoływane bezpiecznie
- [ ] Brak undefined behavior związanego z lifetime zmiennych przechwyconych
- [ ] Poprawne zarządzanie wektorem callbacków

### 4. Modern C++
- [ ] Użycie `std::function<void(int)>` do przechowywania callbacków
- [ ] Prawidłowe przechwycenie zmiennych w lambdzie (`[threshold]`)
- [ ] Lambda jest `const correct`
- [ ] Użycie `const` przy metodzie `emit()`
- [ ] Obsługa callbacks jako `const std::function` lub prawidłowe przeglądanie

### 5. Bezpieczeństwo wyjątków
- [ ] Callbacki mogą rzucać wyjątkami (obsługa jest opcjonalna)
- [ ] `subscribe()` nie rzuca (safe operation)
- [ ] `emit()` bezpiecznie obsługuje callbacks

### 6. Jakość kodu
- [ ] Lambda ma sensowną logikę filtrowania
- [ ] `EventDispatcher` jest czystą implementacją
- [ ] Brak wiszących wskaźników w `std::function`
- [ ] Prawidłowe przeglądanie callbacków w `emit()`

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Błędy składniowe lambd, wiszące referencje, niezdefiniowane zachowanie, kod nie kompiluje się |
| **1 pkt** | Działające filtrowanie, ale brak obsługi `std::function` lub brak implementacji `EventDispatcher` |
| **2 pkt** | Poprawna implementacja obu wymagań, ale drobne braki (np. brak `const` przy `emit()`) |
| **3 pkt** | Czysty, idiomatyczny kod, bezpieczne przechwycenie w lambdzie, prawidłowe obsługi callbacków, `const correctness` |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

Lambda (filter_above_threshold):
[ ] Prawidłowa logika filtrowania
[ ] Przechwycenie threshold przez wartość
[ ] Zwraca poprawny wektor

EventDispatcher:
[ ] subscribe() rejestruje callback
[ ] emit() wywoła callbacki w kolejności
[ ] Prawidłowe przekazanie eventCode

Bezpieczeństwo:
[ ] Brak wiszących referencji
[ ] Poprawne zarządzanie lifetime
[ ] Const correctness

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
