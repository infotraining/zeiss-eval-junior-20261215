# Zadanie 12: Object-Oriented Programming (Enkapsulacja i Kompozycja) – Arkusz oceny

## Opis zadania
Implementacja enkapsulacji z ochroną niezmienników oraz wstrzykiwanie zależności w testach.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] Klasa `SimpleDate` validuje rok >= 1900 w konstruktorze
- [ ] `SimpleDate` validuje miesiąc (1-12) w konstruktorze
- [ ] `SimpleDate` validuje dzień (1-31) w konstruktorze
- [ ] Metoda `set_month()` validuje miesiąc (1-12)
- [ ] Błędne dane rzucają `std::invalid_argument`
- [ ] Wyjątek nie zmienia stanu obiektu (silna gwarancja)
- [ ] `NotificationService.send_alert()` wywołuje `logger.log()`
- [ ] Test za pomocą mockowania zweryfikuje wywołanie

### 3. Bezpieczeństwo pamięci
- [ ] Brak wycieków pamięci
- [ ] Poprawne zarządzanie zaleznościami
- [ ] Brak undefined behavior

### 4. Modern C++ – Enkapsulacja i Kompozycja
- [ ] Pola klasy prywatne (`private:`)
- [ ] Publiczne getter'y i setter'y
- [ ] Validacja w setter'ach
- [ ] Silna gwarancja wyjątków (walidacja przed modyfikacją)
- [ ] Zależności przekazane przez interfejs (dependency injection)
- [ ] `const correctness` przy metodach (getter'y są `const`)

### 5. Niezmienniki klasy
- [ ] `year >= 1900`
- [ ] `1 <= month <= 12`
- [ ] `1 <= day <= 31`
- [ ] Walidacja zarówno w konstruktorze jak i setter'ach
- [ ] Silna gwarancja: stan nie zmienia się przy błędnych danych

### 6. Testowanie i mockowanie
- [ ] Test tworzy `NotificationService` z mockowanym logger'em
- [ ] Test sprawdza czy `send_alert()` wywołuje `logger.log()`
- [ ] Test weryfikuje poprawną wiadomość
- [ ] Użycie interfejsu zamiast konkretu (dependency injection)
- [ ] Mock lub test double prawidłowo weryfikuje współpracę

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Publiczne pola bez walidacji, użycie dziedziczenia zamiast kompozycji, brak testów, niezdefiniowane zachowanie |
| **1 pkt** | Walidacja tylko w konstruktorze, brak walidacji w `set_month()`, brak mockowania w testach |
| **2 pkt** | Poprawna enkapsulacja i wstrzykiwanie zależności przez interfejs, ale brak pełnego mockowania |
| **3 pkt** | Pełna ochrona niezmienników (silna gwarancja wyjątków), czysta kompozycja, test z prawidłowym mockingiem |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

SimpleDate - Enkapsulacja:
[ ] Pola prywatne
[ ] Validacja roku (>= 1900)
[ ] Validacja miesiąca (1-12)
[ ] Validacja dnia (1-31)
[ ] Walidacja w konstruktorze
[ ] Walidacja w set_month()
[ ] std::invalid_argument rzucany
[ ] Silna gwarancja wyjątków (stan nie zmienia się)

NotificationService - Kompozycja:
[ ] ZależnośćLogger przekazana (dependency injection)
[ ] send_alert() wykorzystuje logger
[ ] Interfejs Logger (nie konkretn klasa)

Testowanie:
[ ] Test mockuje logger
[ ] Weryfikuje czy send_alert() wywoła logger.log()
[ ] Sprawdza poprawną wiadomość
[ ] Prawidłowy test double

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
