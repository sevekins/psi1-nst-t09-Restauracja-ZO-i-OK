# Notatka ze spotkania — Wywiad z klientem

**Data spotkania:** 2026-12-02  
**Data aktualizacji notatki:** 2026-12-05  
**Temat:** Wywiad z klientem dotyczący systemu obsługi restauracji  
**Uczestnicy:** 
- Ze strony projektu: Serhii Sevekin (PM), Wojciech Kamiński (Analityk), Ksawier Michalik (Architekt), Jakub Kanadys (UX/QA)
- Ze strony klienta: Właściciel restauracji

## 1. Cel spotkania
Omówienie obecnych procesów w restauracji, potwierdzenie założeń projektowych (z sekcji 1.2 i 1.7 dokumentu wizji) oraz zebranie wymagań biznesowych.

## 2. Tabela ustaleń z wywiadu (Fakty)

| # | Ustalenie (fakt) | Typ | Gdzie trafia |
|---|---|---|---|
| U-01 | Klient oczekuje zamawiania przez QR przy stoliku. | WF | WF-01, US-01 |
| U-02 | W weekendy ruch jest dwukrotnie większy niż w tygodniu. | WNF | WNF-03 (Wydajność) |
| U-03 | Obsługa podziału rachunku na kilka osób jest kluczowa. | WF | WF-12 |
| U-04 | System nie musi obsługiwać własnych kurierów. | RB | Z-01, ADR-0006 |
| U-05 | Płatności online tylko przez zewnętrzną bramkę (BLIK/karta). | WNF | WNF-05 (Bezpieczeństwo) |

## 3. Zwrot akcji (Z-01)
- **Opis:** Pod koniec wywiadu klient zapytał: *"A czy ten wasz system obsłuży też dostawy do domów?"*
- **Reakcja zespołu:** Poinformowaliśmy klienta, że w obecnej wersji (MVP na ten semestr) skupiamy się na zamówieniach na miejscu i odbiorze osobistym. Zapewniliśmy, że architektura będzie gotowa na rozbudowę, ale logistyka dostaw to osobny, duży moduł.
- **Decyzja (z dnia 2026-12-05):** Odrzucenie dostaw w MVP. Zapisano w `00_zarzadzanie.md` jako **ADR-0006** oraz w `01_wizja_i_zakres.md` jako **Poza zakresem**.

## 4. Zmiany w założeniach
- Potwierdzono założenie o pracy w LAN.
- Potwierdzono założenie o szybkości działania systemu (czas do kuchni ≤ 1s), ale dodano wymóg obsługi większego ruchu w weekendy (WNF-03).

## 5. Następne kroki
| Zadanie | Odpowiedzialny | Termin |
|---|---|---|
| Zaktualizować `01` i `00` o zwrot akcji Z-01 | Serhii Sevekin | 2026-12-05 (zrobione) |
| Wpisać ustalenia U-01 do U-05 do `03_wymagania.md` | Wojciech Kamiński | 2026-12-06 |
| Przygotować diagram C4 z bramką płatniczą | Ksawier Michalik | 2026-12-06 |
