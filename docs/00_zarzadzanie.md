# 00 — Zarządzanie projektem

## 1. Sposób pracy

### Model pracy
- Praca zespołowa w modelu iteracyjno-przyrostowym, z podziałem na kamienie milowe m1–m4.
- Spotkania zespołu: 1× w tygodniu na kanale głosowym **Discord** (status, blokery, plan na kolejny tydzień).
- Komunikacja asynchroniczna: GitHub Issues + tablica zadań (Projects), komentarze w PR.
- Każda zmiana w dokumentacji i kodzie przechodzi przez Pull Request i code review (min. 1 osoba).
- Gałęzie: `main` (stabilna), `dev` (integracyjna), `feat/<id>-<krótki-opis>`.
- Commity w konwencji Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
- Identyfikatory artefaktów nadawane zgodnie z README (nie zmieniane po nadaniu).
- Pełna macierz odpowiedzialności (RACI) oraz szczegółowe role znajdują się w głównym pliku `README.md` repozytorium.

### Role w zespole

Zespół liczy 4 osoby, dlatego role UX/UI oraz QA/wdrożenie zostały połączone i przypisane do jednej osoby.

- **Kierownik projektu (PM)** — Serhii Sevekin (@sevekins)  
  Planuje pracę (Issues, tablica zadań), pilnuje terminów, organizuje spotkania (notatki w `docs/spotkania/`), prowadzi rejestr ryzyk, odpowiada za komunikację z prowadzącym.  
  *Właściciel sekcji:* `00_zarzadzanie`, `01_wizja_i_zakres`, `11_plan_realizacji`.

- **Analityk biznesowy / analityk wymagań** — Wojciech Kamiński (@wkaminski45-ops)  
  Prowadzi wywiad z klientem, tworzy słownik pojęć, pisze historyjki z kryteriami akceptacji (MoSCoW), modeluje procesy i przypadki użycia.  
  *Właściciel sekcji:* `02_slownik`, `03_wymagania`, `04_procesy_i_przypadki_uzycia`.

- **Architekt systemu / projektant bazy danych** — Ksawier Michalik (@KsawierM)  
  Proponuje architekturę (C4) i technologie, zapisuje decyzje w ADR, projektuje model dziedziny (diagram klas), model danych (ERD) i słownik danych, projektuje kluczowe interakcje (sekwencje) i API.  
  *Właściciel sekcji:* `05_architektura` (wraz z `adr/`), `06_model_danych`, `08_bezpieczenstwo`.

- **Projektant UX/UI + Inżynier jakości i wdrożenia (QA)** — Jakub Kanadys (@skull879)  
  Ustala persony i ścieżki użytkownika, przygotowuje makiety (Figma/Penpot), sprawdza projekt pod kątem heurystyk Nielsena i WCAG 2.2. Opracowuje strategię i plan testów, przypadki testowe, model wdrożenia (środowiska, diagram wdrożenia, plan wdrożenia, kopie zapasowe). Prowadzi macierz śledzenia wymagań.  
  *Właściciel sekcji:* `07_interfejs_uzytkownika` (wraz z `makiety/`), `09_wdrozenie`, `10_testy_i_jakosc`, `macierz_sledzenia.md`.

## 2. Harmonogram tagów

| Tag | Zawartość | Termin | Status |
|---|---|---|---|
| `m1` | Repozytorium, tablica zadań, zespół i RACI, wizja i zakres, interesariusze, rejestr ryzyk, wstępny słownik, ćwiczenie git, pytania do wywiadu | 06.12.2026 | 🟨 |
| `m2` | Słownik, wymagania WF/WNF z MoSCoW, reguły biznesowe, historyjki z kryteriami akceptacji, C4 kontekst, protokół wywiadu, aktualizacja zakresu | 06.12.2026 | 🟨 |
| `m3` | UC, procesy, model dziedziny, ERD, architektura, ADR, bezpieczeństwo | — | ⬜ |
| `m4` | UI, wdrożenie, testy, plan realizacji, macierz śledzenia | — | ⬜ |
| `v1.0` | Wersja końcowa dokumentacji i systemu | — | ⬜ |

## 3. Rejestr ryzyk (RYZ)

Ocena: P — prawdopodobieństwo (1–5), W — wpływ (1–5), E = P×W.

| ID | Ryzyko | P | W | E | Mitygacja | Właściciel |
|---|---|---|---|---|---|---|
| RYZ-01 | Zmiana wymagań w trakcie semestru (np. dopisanie modułu reklamacji) | 4 | 3 | 12 | Zamrożenie zakresu MVP po m2; zmiany tylko przez change request; backlog „nice to have” | PM |
| RYZ-02 | Niedostępność członka zespołu (choroba, praca zawodowa) | 3 | 4 | 12 | Wiedza rozproszona (pair review), dokumentacja w repo, RACI z zastępstwem | PM |
| RYZ-03 | Błędy w modelu danych ujawnione dopiero na etapie UI | 3 | 4 | 12 | Wczesny prototyp ERD, review architekta, ADR dla kluczowych decyzji | Architekt |
| RYZ-04 | Niespójność dokumentacji z kodem (dryf) | 4 | 3 | 12 | Macierz śledzenia WF↔UC↔TC, review PR, checklista „docs updated?” | QA |
| RYZ-05 | Problemy z integracją płatności online (bramka BLIK/karta) | 3 | 5 | 15 | Abstrakcja PaymentGateway, mock w testach, fallback na płatność stacjonarną | Architekt |
| RYZ-06 | Przekroczenie czasu odpowiedzi przy szczycie (20 kelnerów, 10 kucharzy, 50 zamówień) | 2 | 4 | 8 | Testy wydajnościowe, indeksy BD, cache menu, limity zapytań | Architekt |
| RYZ-07 | Utrata danych przy awarii zasilania | 2 | 5 | 10 | Backup co 6h, UPS ≥15 min, transakcyjność, WAL, tryb offline z synchronizacją | Architekt |
| RYZ-08 | Niezgodność z RODO / przepisami fiskalnymi | 2 | 5 | 10 | Konsultacja prawa, anonimizacja, retencja 5 lat, audyt logów | PM/Architekt |
| RYZ-09 | Klient oczekuje modułu dostaw (logistyki kurierskiej) | 3 | 5 | 15 | Zapisano jako "Won't (this time)"; skupiamy się na odbiorach osobistych (Pickup). Zapisano decyzję ADR-0006. | PM | 2026-12-05 |

## 4. Dziennik decyzji (ADR — skrót)

Pełne ADR w `docs/05_architektura.md`. Poniżej rejestr decyzji projektowych.

| ID | Data | Decyzja | Kontekst | Konsekwencje |
|---|---|---|---|---|
| ADR-0001 | 2026-11-11 | Repozytorium monorepo (docs + kod) | Mały zespół, spójność wersji | Prostsze CI, ale większe repo |
| ADR-0002 | 2026-11-11 | Identyfikatory artefaktów z prefiksami (CEL-, WF-, UC-…) | Wymóg śledzenia | Konieczna dyscyplina nazewnicza |
| ADR-0003 | 2026-11-11 | Model pracy iteracyjny z tagami m1–m4 | Ograniczony czas semestru | Wczesne MVP, przyrostowa dokumentacja |
| ADR-0004 | 2026-11-11 | System działa w LAN z opcjonalnym dostępem do internetu (płatności) | Wymóg WNF-17 | Architektura lokalna + adapter do bramki płatniczej |
| ADR-0005 | 2026-11-11 | MVP = moduły: rezerwacje, zamówienia (kelner/kuchnia), menu, płatności stacjonarne | Ograniczenie zakresu semestru | Reklamacje, raporty zaawansowane, aplikacja klienta — poza MVP |
| ADR-0006 | 2026-12-05 | Odrzucenie obsługi dostaw (kurierów) w wersji MVP | Zwrot akcji Z-01 z wywiadu (klient zapytał o dostawy) | System obsłuży tylko DINE_IN (na miejscu) i PICKUP (odbiór osobisty). Zapisano w 01 jako Poza zakresem. Zaktualizowano słownik. |
