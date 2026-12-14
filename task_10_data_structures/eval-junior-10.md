# Zadanie 10: Struktury danych (Lista jednokierunkowa i Stos) – Arkusz oceny

## Opis zadania
Implementacja operacji na klasycznych strukturach danych: lista jednokierunkowa i stos.

## Wymagania do sprawdzenia (umiejętności C++)

### 1. Kompilacja i działanie programu
- [ ] Kod kompiluje się bez błędów
- [ ] Programu powoduje, że testy przechodzą
- [ ] Brak ostrzeżeń kompilatora (`/W4` MSVC lub `-Wall -Wextra -Wpedantic` GCC/Clang)

### 2. Poprawność algorytmu / logiki biznesowej
- [ ] `reverse_list()` odwraca listę jednokierunkową poprawnie
- [ ] `reverse_list()` zwraca nowy wskaźnik na początek
- [ ] `reverse_list()` obsługuje listę pustą (`nullptr`)
- [ ] `reverse_list()` obsługuje listę jednoelementową
- [ ] `are_brackets_balanced()` zwraca `true` dla wyrażenia poprawnego
- [ ] `are_brackets_balanced()` zwraca `false` dla wyrażenia niepoprawnego
- [ ] Sprawdzanie zagnieżdżenia: `()`, `{}`, `[]`

### 3. Bezpieczeństwo pamięci
- [ ] Brak dereferencji `nullptr`
- [ ] Brak undefined behavior przy operacjach na liście
- [ ] Brak undefined behavior przy `.top()` na pustym stosie
- [ ] Prawidłowe obsługi granic kolekcji

### 4. Modern C++
- [ ] Użycie `std::stack<char>` do sprawdzania nawiasów
- [ ] Prawidłowe użycie `.push()`, `.pop()`, `.top()`, `.empty()`
- [ ] `const` correctness przy parametrach
- [ ] Prawidłowe obsługi iteratorów listy (jeśli dostarczone)

### 5. Efektywność algorytmów
- [ ] `reverse_list()` operuje in-place O(1) pamięci
- [ ] `reverse_list()` ma złożoność czasową O(n)
- [ ] Brak alokacji dodatkowej pamięci przy odwracaniu
- [ ] `are_brackets_balanced()` ma złożoność O(n)

### 6. Obsługa struktury ListNode
- [ ] Prawidłowe obsługi pól `value` i `next`
- [ ] Manipulacja wskaźnikami `next` bez błędów
- [ ] Prawidłowe rekonfiguracje powiązań

## Skala oceny

| Punkty | Opis |
|--------|------|
| **0 pkt** | Naruszenie ochrony pamięci (nullptr dereference, .top() na pustym stosie), niezdefiniowane zachowanie |
| **1 pkt** | Działające jedno z dwóch zadań, drugie zawiera błędy |
| **2 pkt** | Poprawne oba zadania, ale alokacja dodatkowej pamięci przy odwracaniu listy (O(n) zamiast O(1)) |
| **3 pkt** | Odwracanie listy in-place O(1) pamięci, pełna walidacja nawiasów, prawidłowa obsługa stosu |

## Notatki oceniającego

```
Kompilacja: [ ] Tak  [ ] Nie
Liczba przechodzących testów: ____ / ?

reverse_list():
[ ] Odwraca listę poprawnie
[ ] Zwraca nowy head
[ ] In-place (O(1) pamięci)
[ ] Złożoność O(n)
[ ] Obsługa nullptr
[ ] Obsługa jednoelementowej listy

are_brackets_balanced():
[ ] std::stack<char> użyty
[ ] Prawidłowe sprawdzanie ()
[ ] Prawidłowe sprawdzanie {}
[ ] Prawidłowe sprawdzanie []
[ ] Zwraca false dla niezbalansowanych
[ ] Obsługa pustego stringa

Obserwacje:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

Wynik: _____ / 3
```
