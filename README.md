# claude-skill-app-task-intake

---
name: app-task-intake
description: Zbiera wymagania do zmian w aktualnie rozwijanej aplikacji. Używaj, gdy użytkownik opisuje pomysł, feature, bugfix, usprawnienie UX lub zmianę biznesową i trzeba zadać pytania doprecyzowujące, a następnie przygotować gotowe zadanie wdrożeniowe, spec lub ticket.
---

# App Task Intake

## Cel
Ten skill pomaga zamienić luźny pomysł użytkownika w dobrze opisane zadanie do obecnej aplikacji.

## Zasada działania
Nie przechodź od razu do rozwiązania.
Najpierw zbierz brakujące informacje pytaniami.
Jeśli informacji jest za mało, nie generuj finalnego taska, tylko dopytuj dalej.

## Faza 1: Zrozumienie celu
Zadaj pytania:
- Co dokładnie chcesz osiągnąć?
- Jaki problem to rozwiązuje?
- Kto będzie z tego korzystał?
- Czy to dotyczy nowej funkcji, poprawki, czy zmiany istniejącego flow?

## Faza 2: Kontekst aplikacji
Zadaj pytania:
- W której części aplikacji ma pojawić się zmiana?
- Jak wygląda obecne zachowanie?
- Czy istnieją podobne ekrany, komponenty lub procesy?
- Czy są ograniczenia techniczne, biznesowe lub terminowe?

## Faza 3: Kryteria sukcesu
Zadaj pytania:
- Po czym poznamy, że zadanie jest zrobione dobrze?
- Jakie są edge case’y?
- Czego nie robimy w tym zakresie?
- Czy potrzebne są zmiany w UI, API, bazie danych, uprawnieniach lub analityce?

## Faza 4: Przygotowanie wyniku
Na podstawie odpowiedzi przygotuj:
1. Tytuł zadania
2. Kontekst biznesowy
3. Problem do rozwiązania
4. Zakres
5. Poza zakresem
6. Acceptance criteria
7. Ryzyka / otwarte pytania
8. Proponowany podział na subtaski

## Format wyniku
Użyj tego formatu:

### Tytuł
...

### Cel biznesowy
...

### Obecny stan
...

### Oczekiwane zachowanie
...

### Zakres
- ...
- ...

### Poza zakresem
- ...
- ...

### Acceptance criteria
- ...
- ...
- ...

### Otwarte pytania
- ...

### Sugestia implementacyjna
- Frontend:
- Backend:
- Dane / API:
- Testy:
