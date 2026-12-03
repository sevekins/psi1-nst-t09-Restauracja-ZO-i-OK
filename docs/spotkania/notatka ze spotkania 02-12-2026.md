# Notatka ze spotkania — Wywiad z klientem

**Data:** 2026-12-02  
**Temat:** Wywiad z klientem dotyczący systemu obsługi restauracji  
**Uczestnicy:** 
- Ze strony projektu: Serhii Sevekin (PM), Wojciech Kamiński (Analityk), Ksawier Michalik (Architekt), Jakub Kanadys (UX/QA)
- Ze strony klienta: Właściciel restauracji

## 1. Cel spotkania
Omówienie obecnych procesów w restauracji, potwierdzenie założeń projektowych (z sekcji 1.2 i 1.7 dokumentu wizji) oraz zebranie wymagań biznesowych.

## 2. Główne ustalenia
- **Problemy klienta:** Największym wyzwaniem jest ręczne przekazywanie zamówień do kuchni (powoduje pomyłki) oraz brak centralnego systemu rezerwacji (zdarzają się podwójne rezerwacje).
- **Skala lokalu:** Potwierdzono założenie o szczytowym ruchu (ok. 20 kelnerów, 10 kucharzy). Klient zaznaczył, że w weekendy ruch jest dwukrotnie większy.
- **Płatności:** Restauracja obsługuje gotówkę, karty i BLIK. Klient oczekuje sprawnego podziału rachunku na kilka osób.
- **Tryb offline:** Klient potwierdził, że internet czasami wysiada, więc praca w LAN i tryb offline (min. 2h) są kluczowe.
- **Raporty:** Menedżer potrzebuje prostego, dziennego raportu sprzedaży dostępnego od razu po zamknięciu dnia.

## 3. Zmiany w założeniach
- Założenie nr 1 (skala ruchu) wymaga korekty – w weekendy obciążenie jest wyższe niż początkowo zakładano.
- Pozostałe założenia (dostępność 99,9%, czas do kuchni ≤ 1s, szkolenie 15 min) zostały w pełni potwierdzone przez klienta.

## 4. Nowe pomysły / wymagania
- Możliwość oznaczenia w systemie stolika jako „VIP” lub „dla palących”.
- Automatyczne powiadomienie kelnera (dźwięk), gdy kuchnia oznaczy zamówienie jako gotowe.

## 5. Następne kroki
| Zadanie | Odpowiedzialny | Termin |
|---|---|---|
| Zaktualizować skalę ruchu w `01_wizja_i_zakres.md` (dodać info o weekendach) | Wojciech Kamiński | 2026-12-05 |
| Dodać nowe pomysły do backlogu w `03_wymagania.md` | Wojciech Kamiński | 2026-12-05 |
| Zaktualizować rejestr ryzyk (ryzyko przeciążenia w weekendy) | Serhii Sevekin | 2026-12-06 |