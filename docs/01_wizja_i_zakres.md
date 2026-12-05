# 01 — Wizja i zakres

## 1. Problem

Restauracja działa dziś w modelu ręcznym: rezerwacje w notesach/arkuszach, zamówienia przekazywane ustnie lub na kartkach, nieaktualna dostępność dań. Skutki:
- podwójne rezerwacje i pomyłki w przypisaniu stolików,
- wydłużony czas obsługi i przekazywania zamówień do kuchni,
- brak kontroli nad bieżącą działalnością i brakiem danych do decyzji,
- trudność w rozliczaniu (podział rachunku, napiwki, różne formy płatności),
- brak historii i audytowalności operacji.

## 2. Cele SMART

### CEL-01 — Skrócenie czasu obsługi zamówienia
Skrócić średni czas od złożenia zamówienia przez kelnera do pojawienia się go w panelu kuchni **z ~5 min (ręcznie) do ≤ 1 s** w 95% przypadków, mierzalne w logach systemu, **do końca semestru (v1.0)**.

### CEL-02 — Eliminacja podwójnych rezerwacji
Osiągnąć **0 przypadków podwójnej rezerwacji tego samego stolika w tym samym terminie** w testach akceptacyjnych i pilocie, dzięki walidacji dostępności w module rezerwacji, **do m4**.

### CEL-03 — Skrócenie czasu wdrożenia nowego kelnera
Nowy kelner po **≤ 15 minutach szkolenia** wykonuje samodzielnie: przyjęcie zamówienia, wysłanie do kuchni, wystawienie rachunku (kryterium z WNF-11), weryfikowane testem użyteczności, **do m4**.

### CEL-04 — Dostępność danych do decyzji
Umożliwić menedżerowi wygenerowanie **dobowego raportu sprzedaży w ≤ 5 s** dla ponad 1000 transakcji (WNF-5), **do v1.0**.

## 3. Interesariusze (INT) i mapa

| ID | Interesariusz | Rola | Wpływ | Zainteresowanie | Strategia |
|---|---|---|---|---|---|
| INT-01 | Klient restauracji | końcowy odbiorca usług | wysoki | wysoki | zarządzaj blisko |
| INT-02 | Kelner | obsługa sali, zamówienia, płatności | wysoki | wysoki | zarządzaj blisko |
| INT-03 | Kucharz | realizacja zamówień, statusy | wysoki | wysoki | zarządzaj blisko |
| INT-04 | Menedżer restauracji | menu, raporty, nadzór | wysoki | wysoki | zarządzaj blisko |
| INT-05 | Administrator systemu | konta, bezpieczeństwo, backup | średni | średni | utrzymuj zadowolenie |
| INT-06 | Właściciel lokalu (Decydent) | podejmuje decyzje finansowe, ustala budżet | wysoki | średni | utrzymuj zadowolenie |
| INT-07 | Urząd skarbowy / organy (Regulator) | zgodność fiskalna, RODO | wysoki | niski | monitoruj |
| INT-08 | Dostawca bramki płatniczej (System zewn.) | integracja płatności online | średni | niski | monitoruj |

### Mapa interesariuszy (macierz wpływ × zainteresowanie)

| ID | Interesariusz | Wpływ (1–5) | Zainteresowanie (1–5) | Ćwiartka mapy | Strategia |
|---|---|---|---|---|---|
| INT-01 | Klient | 5 | 5 | Zarządzaj blisko | angażuj w testy |
| INT-02 | Kelner | 5 | 5 | Zarządzaj blisko | szkolenia, feedback |
| INT-03 | Kucharz | 5 | 4 | Zarządzaj blisko | warsztaty panelu |
| INT-04 | Menedżer | 5 | 5 | Zarządzaj blisko | raporty, decyzje |
| INT-05 | Administrator | 3 | 3 | Utrzymuj zadowolenie | dokumentacja techniczna |
| INT-06 | Właściciel | 4 | 3 | Utrzymuj zadowolenie | raporty finansowe |
| INT-07 | Bramka płatnicza | 3 | 2 | Monitoruj | umowa SLA |
| INT-08 | Urząd/RODO | 4 | 2 | Monitoruj | audyt zgodności |

## 4. Aktorzy

- **Klient** — rezerwacja, przegląd menu, zamówienie QR/aplikacja, wezwanie kelnera, płatność mobilna, historia zamówień.
- **Kelner** — rezerwacje stacjonarne, tworzenie/modyfikacja zamówień, wysyłka do kuchni, podział rachunku, płatności, reklamacje.
- **Kucharz** — podgląd aktywnych zamówień, zmiana statusu przygotowania, oznaczenie gotowości.
- **Menedżer Restauracji** — menu, promocje, raporty sprzedaży, nadzór, rozpatrywanie reklamacji i rabatów.
- **Administrator Systemu** — konta i role, konfiguracja, logi, backupy, bezpieczeństwo.

## 5. MVP (Minimum Viable Product)

Zakres MVP (must-have na `v1.0`):
- Rezerwacje stolików (PU_01, PU_06) z walidacją dostępności i statusami stolika.
- Zamówienia kelnerskie i kuchenne (PU_07–PU_09, PU_13–PU_14) z przypisaniem do stolika i statusami.
- Zamówienia online przez kod QR (klient przy stoliku) oraz z odbiorem osobistym (Pickup).
- Zarządzanie menu i dostępnością dań (PU_15, PU_16).
- Płatności stacjonarne (PU_11) + generowanie rachunku/paragonu (WF-17, WF-19).
- Logowanie i role (WF-25, WF-26) + logowanie zdarzeń (WNF-16).
- Podstawowy raport dobowy sprzedaży (PU_17).

## 6. Poza zakresem (Out of scope)

- **Moduł dostaw (logistyka kurierska)** — decyzja podjęta po wywiadzie (Z-01, ADR-0006). System obsłuży tylko zamówienia na miejscu i odbiór osobisty.
- **Moduł magazynowy / gospodarka składnikami** — integracja tylko przez import, bez zarządzania stanami w v1.0.
- **Pełna aplikacja mobilna klienta (iOS/Android)** — w MVP klient korzysta z interfejsu webowego (PWA) po zeskanowaniu kodu QR.
- **Zaawansowana analityka BI i prognozowanie popytu** — poza v1.0.
- **Integracja z systemami kadrowo-płacowymi** — tylko zapewnienie braku konfliktów (WNF-19), bez pełnej integracji.

## 7. Systemy zewnętrzne

| System | Cel | Kierunek | Uwagi |
|---|---|---|---|
| Bramka płatnicza (BLIK/karta) | autoryzacja płatności mobilnych | system → bramka | wymaga internetu, tylko dla płatności online |
| Drukarka fiskalna | paragony/faktury | system → drukarka | zgodność z Ustawą o VAT |
| System magazynowy | stany składników | import | opcjonalny, bez konfliktów |
| Usługa backupu w chmurze | kopie zapasowe co 6h | system → chmura | szyfrowanie |
| Dostawca e-mail/SMS | potwierdzenia rezerwacji | system → dostawca | opcjonalne |

## 8. Założenia

- Restauracja posiada sieć LAN i serwer lokalny z UPS.
- Personel ma dostęp do terminali/tabletów w sieci lokalnej.
- Bramka płatnicza udostępnia API REST z sandboxem.
- Klienci mają smartfony (dla QR/płatności mobilnych).
- Ruch szczytowy: 20 kelnerów, 10 kucharzy, 50 aktywnych zamówień (WNF-4).

## 9. Ograniczenia

- System musi działać w LAN; internet tylko dla płatności online (WNF-17).
- Zgodność fiskalna i RODO (WNF-20, WNF-21), retencja danych 5 lat (WNF-22).
- Dostępność 99,9% w godzinach 10:00–23:00 (WNF-6).
- Tryb offline ≥ 2h z synchronizacją (WNF-7).
- Czas restartu po awarii ≤ 2 min (WNF-8).
- Budżet i czas: jeden semestr, zespół 4-osobowy.

## 10. Analiza istniejących rozwiązań

### 10.1. Dotykowe POS dla gastronomii
**Zalety:** dojrzałe, obsługa fiskalna, podział rachunku, przypisanie stolików, raporty.
**Wady:** często ciężki UI, licencje, słaba obsługa trybu offline, brak elastyczności dla niestandardowych promocji.
**Wnioski:** przejmujemy wzorce (statusy stolika, podział rachunku, raporty), ale stawiamy na lekki UI i offline.

### 10.2. Systemy rezerwacji online
**Zalety:** wygodna rezerwacja dla klienta, potwierdzenia, kalendarz dostępności.
**Wady:** zwykle brak integracji z kuchnią i zamówieniami, osobny ekosystem, opłaty abonamentowe.
**Wnioski:** rezerwacje łączymy z zamówieniami i statusami stolika w jednym systemie.

### 10.3. Aplikacje self-order QR
**Zalety:** odciążenie kelnerów, szybkie zamówienia, mniej błędów.
**Wady:** zależność od internetu, konieczność onboardingu klienta, ryzyko niedostępności dań w trakcie.
**Wnioski:** QR traktujemy jako rozszerzenie (poza MVP), z walidacją dostępności dań przy wysyłce.

### 10.4. Arkusze kalkulacyjne / notes (rozwiązanie obecne)
**Zalety:** zero kosztu, elastyczność.
**Wady:** brak walidacji, podwójne rezerwacje, brak audytu, brak raportów w czasie rzeczywistym.
**Wnioski:** to punkt wyjścia — system musi wyeliminować te wady (CEL-01, CEL-02).
