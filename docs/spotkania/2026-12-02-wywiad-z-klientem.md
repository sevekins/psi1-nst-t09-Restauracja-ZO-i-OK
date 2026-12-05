# Wywiad z klientem — System obsługi Restauracji

Data spotkania: 2026-12-02  
Data aktualizacji: 2026-12-05  
Miejsce: spotkanie online (Discord) / sala zajęciowa  

## 1. Cel wywiadu

Celem wywiadu jest doprecyzowanie i potwierdzenie wymagań biznesowych oraz zakresu projektowanego systemu obsługi restauracji, a także zebranie informacji o procesach zachodzących w restauracji, problemach dnia codziennego oraz oczekiwaniach wobec systemu. Wywiad ma również zweryfikować założenia przyjęte w dokumencie `01_wizja_i_zakres.md` (sekcje 1.2 i 1.7) oraz pomóc ustalić mierniki sukcesu i przypadki szczególne, które muszą zostać uwzględnione w projekcie.

## 2. Role podczas wywiadu

| Rola | Osoba | Zadanie |
|---|---|---|
| Prowadzący rozmowę (moderator) | Serhii Sevekin | Zadaje pytania, kieruje rozmową, dba o otwartość odpowiedzi |
| Protokolant | Wojciech Kamiński | Zapisuje odpowiedzi, cytaty i wnioski, pilnuje kompletności notatek |
| Strażnik czasu i sprzeczności | Ksawier Michalik | Pilnuje harmonogramu, wychwytuje niespójności i dopytuje o sprzeczne odpowiedzi |
| Obserwator / wsparcie | Jakub Kanadys | Notuje pomysły na UI i przypadki użycia, zadaje pytania uzupełniające |

## 3. Założenia do potwierdzenia

Poniższe założenia wynikają z dokumentu `01_wizja_i_zakres.md` i wymagają potwierdzenia lub korekty przez klienta.

1. **Skala ruchu w godzinach szczytu** — zakładamy 20 kelnerów, 10 kucharzy i 50 aktywnych zamówień jednocześnie (→ 1.7 WNF-4).  
   *Pytanie pomocnicze: czy te liczby odpowiadają realnej skali lokalu?*
2. **Dostępność systemu** — zakładamy 99,9% w godzinach 10:00–23:00 (→ 1.7 WNF-6).  
   *Pytanie pomocnicze: czy godziny otwarcia są stałe we wszystkie dni tygodnia?*
3. **Praca w LAN** — zakładamy, że system działa w sieci lokalnej, a internet jest potrzebny tylko do płatności online (→ 1.7 WNF-17).  
   *Pytanie pomocnicze: czy w lokalu jest stabilne łącze internetowe i sieć LAN?*
4. **Tryb offline** — zakładamy pracę bez internetu przez minimum 2 godziny z późniejszą synchronizacją (→ 1.7 WNF-7).  
   *Pytanie pomocnicze: jak często zdarzają się awarie internetu?*
5. **Czas obsługi zamówienia** — zakładamy skrócenie czasu od złożenia zamówienia do pojawienia się w kuchni do ≤ 1 s (→ 1.2 CEL-01).  
   *Pytanie pomocnicze: jaki jest obecnie średni czas przekazania zamówienia do kuchni?*
6. **Eliminacja podwójnych rezerwacji** — zakładamy 0 przypadków podwójnej rezerwacji w testach i pilocie (→ 1.2 CEL-02).  
   *Pytanie pomocnicze: jak obecnie rozwiązujecie kolizje rezerwacji?*
7. **Czas wdrożenia nowego kelnera** — zakładamy ≤ 15 minut szkolenia do samodzielnej obsługi podstawowych operacji (→ 1.2 CEL-03).  
   *Pytanie pomocnicze: ile czasu zajmuje dziś przeszkolenie nowej osoby?*
8. **Raport dobowy** — zakładamy generowanie raportu sprzedaży w ≤ 5 s dla ponad 1000 transakcji (→ 1.2 CEL-04).  
   *Pytanie pomocnicze: jak obecnie powstają raporty i ile to zajmuje?*

## 4. Pytania do wywiadu

### Grupa A — Procesy biznesowe i codzienna praca

1. **A1.** Jak obecnie wygląda proces od momentu przyjścia klienta do zapłaty rachunku? Proszę opisać krok po kroku, kto i co robi.  
   → 1.1 Problem
2. **A2.** Które momenty w tej codziennej pracy sprawiają najwięcej problemów lub opóźnień?  
   → 1.1 Problem
3. **A3.** Jak obecnie przekazywane są zamówienia z sali do kuchni i jak kuchnia informuje o gotowości potraw?  
   → 1.4 Aktorzy (Kelner, Kucharz)
4. **A4.** W jaki sposób obecnie prowadzone są rezerwacje stolików i co się dzieje, gdy dwie osoby chcą ten sam stolik w tym samym czasie?  
   → 1.2 CEL-02

### Grupa B — Rezerwacje i stoliki

5. **B1.** Jakie informacje są potrzebne przy rezerwacji stolika (dane klienta, liczba osób, preferencje dotyczące miejsca)?  
   → 1.3 Interesariusze (INT-01 Klient)
6. **B2.** Czy zdarzają się sytuacje szczególne, np. rezerwacje grupowe, rezerwacje na całą salę, rezerwacje powtarzalne? Jak powinien je obsługiwać system?  
   → 1.6 Poza zakresem / 1.5 MVP
7. **B3.** Jakie mierniki pozwolą uznać, że moduł rezerwacji działa dobrze (np. liczba podwójnych rezerwacji, czas obsługi rezerwacji)?  
   → 1.2 CEL-02

### Grupa C — Zamówienia i kuchnia

8. **C1.** Jakie informacje muszą znaleźć się w zamówieniu przekazywanym do kuchni (uwagi do dań, alergie, kolejność wydawania)?  
   → 1.4 Aktorzy (Kucharz), 1.5 MVP
9. **C2.** Co powinno się stać, gdy danie stało się niedostępne w trakcie składania zamówienia lub gdy kucharz zgłosi brak składników?  
   → 1.7 WNF-7 (tryb offline), 1.5 MVP (zarządzanie dostępnością dań)
10. **C3.** Jakie statusy zamówienia są potrzebne w kuchni i na sali, żeby personel rozumiał, na jakim etapie jest potrawa?  
    → 1.4 Aktorzy (Kucharz, Kelner)
11. **C4.** Jakie mierniki czasu przygotowania i wydania zamówienia są dla Państwa najważniejsze?  
    → 1.2 CEL-01

### Grupa D — Płatności i rozliczenia

12. **D1.** Jakie formy płatności są obecnie akceptowane i które z nich powinny być obsługiwane przez system w pierwszej kolejności?  
    → 1.7 WNF-20 (zgodność fiskalna)
13. **D2.** Jak często zdarza się podział rachunku i napiwki? Czy system powinien obsługiwać te funkcje od razu, czy w późniejszym etapie?  
    → 1.5 MVP
14. **D3.** Jakie przypadki szczególne występują przy płatnościach (np. zwroty, korekty, faktura na firmę, płatność częściowa)?  
    → 1.7 WNF-20, WNF-21

### Grupa E — Menu, promocje i raporty

15. **E1.** Kto powinien mieć możliwość dodawania i edycji dań oraz zmiany cen? Jak często zmienia się menu?  
    → 1.4 Aktorzy (Menedżer Restauracji)
16. **E2.** Jakie raporty są obecnie potrzebne do zarządzania restauracją i jakie decyzje na ich podstawie są podejmowane?  
    → 1.2 CEL-04

### Grupa F — Bezpieczeństwo, niezawodność i przypadki szczególne

17. **F1.** Jakie dane klientów są gromadzone i jak długo powinny być przechowywane? Czy klienci zgłaszają żądania usunięcia danych?  
    → 1.7 WNF-21 (RODO), WNF-22 (retencja 5 lat)
18. **F2.** Co się dzieje obecnie w sytuacji awarii prądu lub internetu? Jakie są oczekiwania wobec systemu w takich sytuacjach?  
    → 1.7 WNF-7, WNF-8
