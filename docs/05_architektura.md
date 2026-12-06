# 05. Architektura systemu

## 5.1. Styl architektoniczny i uzasadnienie

<!-- np. monolit modularny / trójwarstwowa aplikacja web / SPA + REST API. Szczegółowe uzasadnienia w ADR. -->

## 5.2. Diagram kontekstu (C4, poziom 1)

```mermaid
flowchart TB
    %% Aktorzy (górny rząd)
    klient["<b>Klient</b><br/>[Person]<br/>Przegląda Menu, rezerwuje Stolik<br/>i składa Zamówienie"]
    kelner["<b>Kelner</b><br/>[Person]<br/>Zarządza Stolikami, obsługuje<br/>Zamówienia i rozliczenia"]
    kucharz["<b>Kucharz</b><br/>[Person]<br/>Odbiera Zamówienia i przygotowuje<br/>dania przed Terminem"]

    %% System główny (środkowy rząd)
    subgraph granica ["Granica systemu"]
        sys["<b>System Restauracji</b><br/>[Software System]<br/>Obsługuje Menu, Stoliki, Rezerwacje,<br/>Zamówienia oraz rozliczenia"]
    end

    %% Systemy zewnętrzne (dolny rząd)
    mail["<b>Serwer e-mail / SMS</b><br/>[External System]<br/>Wysyła potwierdzenia Rezerwacji<br/>oraz Faktury"]
    terminal["<b>Terminal płatniczy</b><br/>[External System]<br/>Obsługuje płatności bezgotówkowe<br/>za Zamówienie"]
    drukarka["<b>Drukarka fiskalna</b><br/>[External System]<br/>Rejestruje sprzedaż i drukuje<br/>Paragon"]
    gus["<b>Baza GUS (API NIP)</b><br/>[External System]<br/>Pobiera dane firmy po numerze<br/>NIP do Faktury"]

    %% Relacje aktorów z systemem
    klient -->|"Przegląda Menu, rezerwuje, zamawia<br/>[HTTPS]"| sys
    kelner -->|"Obsługuje Stoliki, Zamówienia, rachunki<br/>[HTTPS]"| sys
    kucharz -->|"Realizuje Zamówienia z Menu<br/>[HTTPS]"| sys

    %% Relacje systemu z systemami zewnętrznymi
    sys -->|"Wysyła powiadomienia i Faktury<br/>[SMTP / HTTPS]"| mail
    sys <-->|"Autoryzacja i status płatności<br/>[HTTPS]"| terminal
    sys <-->|"Fiskalizacja i numer Paragonu<br/>[TCP/IP]"| drukarka
    sys <-->|"Zapytanie NIP i dane firmy<br/>[REST API]"| gus

    %% Style w standardzie C4
    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef ext fill:#666666,stroke:#444444,color:#ffffff

    class klient,kelner,kucharz person
    class sys system
    class mail,terminal,drukarka,gus ext
    style granica fill:none,stroke:#888888,stroke-dasharray: 5 5
```

### Systemy zewnętrzne

| System zewnętrzny | Przekazywane dane | Kierunek przepływu | Zachowanie w przypadku awarii |
| :--- | :--- | :--- | :--- |
| **Serwer e-mail / SMS** | Adres e-mail lub numer telefonu Klienta, potwierdzenie statusu Rezerwacji, plik Faktury (wyjście) | Jednokierunkowy (System → Serwer) | Wiadomość trafia do kolejki ponowień (maks. 3 próby co 2 minuty). Awaria nie blokuje zapisania Rezerwacji ani wystawienia Faktury w lokalu. |
| **Terminal płatniczy** | ID i kwota Zamówienia (wyjście); potwierdzenie lub odrzucenie płatności (wejście) | Dwukierunkowy | Zamówienie pozostaje nieopłacone. Kelner dostaje komunikat o błędzie połączenia i może ponowić próbę lub przyjąć płatność gotówką. |
| **Drukarka fiskalna** | Pozycje Zamówienia z Menu, kwota łączna, forma płatności (wyjście); numer Paragonu lub kod błędu (wejście) | Dwukierunkowy | Dane Paragonu trafiają do lokalnej kolejki wydruków z ponawianiem co 30 s. Kelner widzi alert o błędzie drukarki i nie może zamknąć rozliczenia do czasu usunięcia usterki. |
| **Baza GUS (API NIP)** | Numer NIP podany przez Klienta (wyjście); nazwa i adres firmy do Faktury (wejście) | Dwukierunkowy | Po 5 sekundach braku odpowiedzi system przerywa pobieranie i otwiera formularz do ręcznego wpisania danych firmy przez Kelnera. |

## 5.3. Diagram kontenerów (C4, poziom 2)

```mermaid
flowchart LR
    U((Użytkownik)) -->|HTTPS| FE[Aplikacja SPA<br/>React]
    FE -->|REST/JSON| BE[Backend API<br/>np. Spring Boot / ASP.NET / Django]
    BE -->|SQL| DB[(Baza danych<br/>PostgreSQL)]
    BE -->|SMTP| MAIL[Serwer e-mail]
```

| Kontener | Technologia | Odpowiedzialność |
|---|---|---|
| | | |

## 5.4. Komponenty (C4, poziom 3) – dla backendu

<!-- Moduły/komponenty i ich zależności. -->

## 5.5. Projekt API

<!-- Lista endpointów (lub odnośnik do pliku OpenAPI w docs/api/openapi.yaml). -->

| Metoda | Ścieżka | Opis | Uprawnienia | UC/US |
|---|---|---|---|---|
| POST | /api/reservations | Utworzenie rezerwacji | Klient | UC-01 |

## 5.6. Stos technologiczny (propozycja dla cz. 2)

| Warstwa | Technologia | Uzasadnienie (ADR) |
|---|---|---|
| Frontend | | |
| Backend | | |
| Baza danych | | |
| Testy | | |

## 5.7. Decyzje architektoniczne

Lista ADR w katalogu [adr/](adr/):

| ADR | Tytuł | Status |
|---|---|---|
| [ADR-0000](adr/0000-wzor-adr.md) | Wzór (nie usuwać, kopiować) | wzór |
| ADR-0001 | [pierwsza decyzja zespołu] | |
