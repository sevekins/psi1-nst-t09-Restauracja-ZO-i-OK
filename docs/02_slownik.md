# 02. Słownik pojęć dziedziny

<!--
Zasady:
- Jedno pojęcie, jedna nazwa. Synonimy wpisujemy w osobnej kolumnie i NIE używamy ich w dokumentacji.
- Definicja w języku klienta, bez żargonu technicznego.
- Nazwa angielska posłuży w cz. 2 jako nazwa klasy/tabeli.
- Kolejność alfabetyczna.
-->

| Pojęcie | Nazwa ang. (dla kodu) | Definicja | Synonimy (niezalecane) | Przykład | Powiązane pojęcia |
|---|---|---|---|---|---|
| Faktura | Invoice | Dokument wydawany przez kelnera klientowi dla firm. Potrzebny numer NIP. | | Faktura na firmę ABC za obiad dla 4 osób z NIP 123-456-78-90 | Kelner, Klient, Zamówienie |
|
| Kelner | Waiter | Pracownik restauracji wydająca, odbierająca zamówienia, rozlicza również zamówienia. | | Kelner przyjmuje zamówienie przy stoliku nr 5 i przynosi napoje | Zamówienie, Paragon, Faktura |
|
| Klient | Client | Osoba składająca zamówienie. | | Klient przychodzi do restauracji, siada przy stoliku i składa zamówienie. | Faktura, Kelner, Menu, Paragon, Rezerwacja, Stolik, Zamówienie |
|
| Kucharz | Chef | Osoba przygotowująca zamówienie. | | Kucharz przygotowuje danie X po otrzymaniu zamówienia | Kelner, Menu, Termin, Zamówienie |
|
| Menu | Menu | Zestaw dostępnych w lokalu pozycji przeglądany przez klienta. | | Klient przegląda menu, aby wybrać danie ABCD | Klient, Kelner, Zamówienie |
|
| Paragon | Receipt | Dokument wydany przez Kelnera Klientowi po opłaceniu zamówienia. | | Paragon za XYZ wydany po płatności kartą | Kelner, Klient |
|
| Rezerwacja | Reservation | Zarezerwowanie przez Klienta stolika na określony Termin. Rezerwacja ma Status. | | Rezerwacja stolika 14 na 12.11, 10:00–12:00 | Klient, Stolik, Termin, Status rezerwacji |
|
| Status stolika | Table status | Pokazuje czy stolik aktualnie jest wolny czy zajęty. | | Stolik nr 3 ma status „zajęty” | Stolik, Kelner, Rezerwacja |
|
| Status rezerwacji | Rezervation status | Pokazuje aktulny moment na jakim jest aktualnie zamówienie. | | Rezerwacja na 19:00 ma status „potwierdzona” | Klient, Rezerwacja, Stolik, Termin |
|
| Stolik | Table | Miejsce które przypisywane jest do klienta. Do tego miejsca dostarczane jest później zamówienie. Stokik ma status. | | Stolik nr 14 dla czterech osób | Kelner, Klient, Rezerwacja, Status stolika, Zamówienie |
|
| Termin | Deadline | Czas w jakim jedzenie musi zostać dostarczone do klienta (domu/stolika). | | Dostarczenie zamówienia do 13:30 | Kucharz, Rezerwacja, Status rezerwacji, Zamówienie |
|
| Zamówienie | Order | Zgłoszenie przez klienta wybranych pozycji z menu do przygotowania i wydania | | Zamówienie obejmujące ABC, CDE, EFG | Faktura, Kelner, Klient, Kucharz, Menu, Paragon, Stolik, Termin |

## Wartości wyliczeniowe

<!-- Słowniki wartości: statusy, typy, kategorie. Przydadzą się w modelu danych. -->

### Status rezerwacji

| Wartość | Znaczenie |
|---|---|
| NOWA | Nowa rezerwacja pojawia się w systemie. |
| POTWIERDZONA | Rezerwacja zatwierdzona przez pracownika. |
| ANULOWANA | Rezerwacja została anulowana przez klienta. |
| ZREALIZOWANA | Klient przyszedł i odebrał zarezerwowany stolik. |

### Status stolika

| Wartość | Znaczenie |
|---|---|
| ZAJĘTY | Stolika nie można przydzielić klientowi, do momentu zakończenia posiłku i posprzątania. |
| WOLNY | Stolik można przydzielić klientowi. |
