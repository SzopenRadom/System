# System

Interaktywny panel ofert Plastify z logowaniem użytkowników, kalkulatorem zadaszeń oraz generowaniem wydruków.

## Uruchomienie

1. Skopiuj plik `index.html` do środowiska hostingu (np. WordPress poprzez blok HTML, statyczny hosting, itp.).
2. Osadź kod na stronie – nie wymaga dodatkowego backendu ani zależności.
3. Aplikacja przechowuje dane użytkowników i oferty w pamięci przeglądarki (localStorage), natomiast aktywna sesja logowania trzymana jest w `sessionStorage`, dlatego po odświeżeniu strony należy ponownie się zalogować.

## Funkcjonalności

- Rejestracja i logowanie użytkowników (hasła przechowywane jako skróty SHA-256).
- Kalkulator cen wykorzystujący ceny z aktualnego landing page.
- Automatyczne wyliczenie raty kredytu na podstawie kwoty, oprocentowania i okresu.
- Generowanie oferty gotowej do druku lub zapisu do PDF (funkcja `window.print`).
- Historia ofert per użytkownik z możliwością ponownego wczytania lub usunięcia.
- Zachowywanie roboczych danych formularza.
