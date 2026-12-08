# Etap IV — edycja i archiwizacja quizów

Autor: Arkadiusz Cebula. Data: 1 grudnia 2026.

Przed rozbudową działały konta użytkowników, tworzenie i wyświetlanie prywatnych quizów, rozwiązywanie oraz historia wyników. Rozbudowany proces to zarządzanie własnym quizem.

## Dwie nowe funkcje

1. Edycja własnego quizu: formularz wczytuje tytuł, opis, pytania i poprawne odpowiedzi; poprawny zapis aktualizuje bazę i pokazuje komunikat w bibliotece.
2. Archiwizacja własnego quizu: po potwierdzeniu quiz znika z aktywnej listy i pojawia się w archiwum, a jego dotychczasowe wyniki pozostają dostępne.

## Reguły i uprawnienia

Quizu z zapisanymi wynikami nie można edytować, aby treść quizu odpowiadała historycznym wynikom. Serwer zwraca HTTP 409 i komunikat: „Nie można edytować quizu, który ma już zapisane wyniki. Możesz go zarchiwizować.” Dotychczasowe dane nie ulegają zmianie.

Zarchiwizowany quiz nie przyjmuje nowych rozwiązań ani zmian. Operacje edycji i archiwizacji są dostępne tylko właścicielowi (sprawdzenie `owner_id` w SQL); cudzy i startowy quiz zwracają HTTP 404. Brak sesji zwraca 401, a brak CSRF lub obce Origin — 403.

Transakcja `BEGIN IMMEDIATE` serializuje edycję, archiwizację i zapis wyniku. Pole `revision` wykrywa nieaktualny formularz i rozwiązanie starej wersji quizu. Walidacja wszystkich pól następuje przed zmianami. Migracja dodaje kolumny do istniejącej bazy bez usuwania kont, quizów i wyników.

## Cztery testy ręczne

Wykonano 01.12.2026 w działającej aplikacji na koncie demonstracyjnym `etap4_demo`.

| Test | Kroki | Oczekiwany wynik | Rzeczywisty wynik |
| --- | --- | --- | --- |
| 1. Edycja | Utworzono quiz „Sieci komputerowe” z pytaniem o HTTPS. W edycji zmieniono tytuł na „Bezpieczne połączenia WWW” i opis na „Powtórka protokołów po poprawieniu quizu.”. Zapisano zmiany. | Nowy tytuł i opis w bibliotece oraz potwierdzenie zapisu. | Pojawił się komunikat „Zmiany quizu zostały zapisane.”. Karta quizu pokazała nowy tytuł i opis. |
| 2. Archiwizacja | Po rozwiązaniu quizu wybrano Archiwizuj i Potwierdź archiwizację; sprawdzono bibliotekę, archiwum i historię. | Quiz trafia do archiwum, znika z aktywnej listy, wynik pozostaje. | Quiz otrzymał status „ZARCHIWIZOWANY”. W aktywnej liście został tylko quiz startowy; historia nadal zawierała 1/1 (100%). |
| 3. Naruszenie reguły | Przed archiwizacją rozwiązano quiz (HTTPS, wynik 1/1). Spróbowano zapisać tytuł „Niedozwolona zmiana tytułu”. Po błędzie odświeżono formularz. | Konkretny powód odmowy i niezmienione dane. | Wyświetlił się komunikat o zapisanych wynikach. Po odświeżeniu tytuł ponownie brzmiał „Bezpieczne połączenia WWW”; pytanie i odpowiedzi pozostały. |
| 4. Trwałość danych | Odświeżono bibliotekę po edycji oraz archiwum po archiwizacji. | Zapisane zmiany pozostają po odświeżeniu. | Nowy tytuł i opis pozostały po edycji. Po archiwizacji quiz nadal był w archiwum, a jego wynik w historii. |

Testy wykonano w kolejności 1, odświeżenie, 3, 2, odświeżenie. Trzy podpisane zrzuty znajdują się w osobnym raporcie DOCX do oddania na Teams.

## Testy automatyczne

`python -m unittest discover -s tests -v`: 20 testów zakończonych powodzeniem.
Nowe testy obejmują trwałość edycji, stare wersje formularza i rozwiązania, blokadę edycji po wyniku, archiwizację z zachowaniem historii, kontrolę właściciela/sesji/CSRF, brak częściowego zapisu oraz migrację starej bazy.

Uruchomienie pozostaje bez zmian: `python app.py`, następnie `http://127.0.0.1:8080`. Serwer jest przeznaczony do demonstracji lokalnej.
