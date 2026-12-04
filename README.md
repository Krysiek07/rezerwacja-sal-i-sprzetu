# Rezerwacja sal i sprzętu szkolnego

## Opis projektu

Projekt polega na stworzeniu strony internetowej, na której można rezerwować sale szkolne, projektory i laptopy. Użytkownik wybiera sprzęt lub salę oraz datę i godziny rezerwacji. Jeśli termin jest już zajęty, strona wyświetli odpowiedni komunikat.

## Cel projektu

Celem projektu jest ułatwienie rezerwowania sal i sprzętu w szkole oraz uniknięcie sytuacji, w której dwie osoby rezerwują ten sam zasób w tym samym czasie.

## Funkcje

- Logowanie użytkownika.
- Wyświetlanie listy sal i sprzętu.
- Sprawdzanie dostępnych terminów.
- Dodawanie, edytowanie i usuwanie rezerwacji.
- Sprawdzanie, czy terminy się pokrywają.
- Wyświetlanie historii wypożyczeń.
- Dodawanie uwag o stanie sprzętu.

## Technologie

- HTML, CSS, JavaScript – wygląd i działanie strony.
- Bootstrap, jQuery, jQuery UI – elementy strony.
- React – tworzenie interfejsu.
- Node.js i Express – obsługa danych i rezerwacji.
- PostgreSQL i MongoDB – przechowywanie danych.
- Swagger – dokumentacja API.

## Bazy danych

### PostgreSQL

- Użytkownicy
- Zasoby (sale, projektory, laptopy)
- Rezerwacje

### MongoDB

- Historia wypożyczeń
- Uwagi o stanie sprzętu

## Struktura projektu

[Zobacz diagram w Figma](https://www.figma.com/design/3ejD5OBUG8xkom1JcsYvzN?node-id=1-2)

## Jak działa aplikacja?

[Zobacz diagram w Figma](https://www.figma.com/design/3ejD5OBUG8xkom1JcsYvzN?node-id=1-30)

## Połączenie części projektu

[Zobacz diagram w Figma](https://www.figma.com/design/3ejD5OBUG8xkom1JcsYvzN?node-id=1-50)

## Uruchomienie

Po stworzeniu aplikacji React planuję uruchamiać ją w katalogu frontend za pomocą poleceń:

```bash
npm install
npm run dev
```

## Etapy projektu

- [ ] 1. Analiza, makiety Figma, ERD, repozytorium i README.
- [ ] 2. Node.js, Express, serwisy, JSON i fs.
- [ ] 3. Landing page, HTML/CSS, Bootstrap, jQuery i jQuery UI.
- [ ] 4. MongoDB i PostgreSQL, CRUD, migracje i backup.
- [ ] 5. API i Swagger.
- [ ] 6. React, komponenty, formularze i połączenie z API.
- [ ] 7. Middleware, sesje, cookies, JWT, XSS, CSRF, SQL Injection, HTTPS.
- [ ] 8. Lighthouse, optymalizacja, testy, Docker i CI.
- [ ] 9. Prezentacja projektu (WordPress na ocenę 6).

## Status projektu

Projekt jest w trakcie przygotowania. Obecnie realizowany jest pierwszy etap.
