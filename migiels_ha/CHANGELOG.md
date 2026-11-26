# Lista zmian

## 1.15.16 — 21 listopada 2026

### Ulepszenia
- Licencję MIGIELS przeniesiesz na nowy sprzęt w panelu klienta (Moje aplikacje → Licencja MIGIELS); MIGIELS pokazuje spokojną informację, gdy licencja jest przypisana do innego urządzenia albo została przeniesiona.
- MIGIELS potwierdza licencję przez Smart Service HA — gdy Smart Service HA nie działa albo nie potwierdził urządzenia, MIGIELS mówi wprost, co zrobić.

### Poprawki
- Twoja ręczna zmiana temperatury w pokoju — z aplikacji, panelu albo pokrętłem na termostacie — zostaje do końca bloku harmonogramu; MIGIELS jej już nie nadpisuje.
- Gdy MIGIELS oddaje sterowanie nastawami, wraca Twoja ostatnia nastawa, a nie wcześniejsza kopia; chwilowy brak odczytów termometrów nie wyłącza już nastaw pokoi.

### Po aktualizacji
- Nic do zrobienia.

## 1.15.15 — 21 listopada 2026

### Ulepszenia
- MIGIELS sam poprawia pojemność magazynu energii na podstawie pomiarów z ostatnich 14 dni — bez pytania i bez zmieniania tego, co wpisano w kreatorze.
- Granicę rozładowania magazynu zawsze trzyma falownik, a MIGIELS ją szanuje w planie i w TRUE Zero Export. Gdy ustawienia falownika odbiegają od zalecanych, w „Do uzupełnienia” raz pojawia się podpowiedź z obecnymi wartościami — „Rozumiem” zamyka ją na zawsze.
- Tańsze ładowanie magazynu Victron z sieci ustępuje zawsze Twojemu sterowaniu: gdy ignorujesz sieć albo ładujesz własnym slotem harmonogramu, MIGIELS niczego nie zmienia.
- Ładowanie magazynu z sieci lepiej wykorzystuje przyłącze: MIGIELS osobno pilnuje zabezpieczenia przedlicznikowego i mocy umownej, więc przy mniejszym przyłączu ładuje w nocy, gdy dom bierze mało prądu, zamiast nie ładować wcale.
- Grzałki mogą korzystać z odliczania czasu w przekaźniku: gdy Home Assistant przestanie działać, przekaźnik sam wyłączy grzałkę najpóźniej po 15 minutach.

### Poprawki
- Urządzenia i automatyzacje bez nazwy są opisane swoją rolą (np. „Przekaźnik przed falownikiem”, „Temperatura zewnętrzna”), a nie nazwą techniczną.
- Termometr, który wysyła odczyt tylko przy zmianie temperatury, nie wyłącza już nocą decyzji o ogrzewaniu, a gdy brakuje odczytów, Smart Service HA sam odświeża termometr, a powiadomienie wymienia pomieszczenia bez odczytu.

### Po aktualizacji
- Nic do zrobienia.

## 1.15.14 — 20 listopada 2026

### Nowe
- W kreatorze taryfy wybierasz teraz rodzaj cennika — „Cennik standardowy sprzedawcy” albo „Taryfa zatwierdzona przez Prezesa URE” — z podpowiedzią, gdzie znaleźć go na fakturze, i krokami „Jak zmienić taryfę na URE?”.

### Ulepszenia
- „Dodaj system” w Ustawieniach → Konfiguracja instalacji podpowiada teraz także to, co możesz dołożyć do instalacji, którą już masz: magazyn energii, drugie źródło ciepła, grzałkę w buforze albo w zbiorniku wody, dodatkową prognozę pogody, stację pogodową i TRUE Zero Export. Każda pozycja otwiera tylko swoje pytanie kreatora.
- Porównanie taryf pokazuje grupy (G11, G12, G12w, G12r…) Twojego rodzaju cennika, wlicza stałą opłatę handlową sprzedawcy i podpowiada, ile kosztowałaby ta sama grupa w drugim rodzaju cennika.
- Plan energii uwzględnia koszt zużycia magazynu przy ładowaniu z sieci, a pojemność i sprawność magazynu sprawdza z pomiarów z ostatnich 14 dni.

### Poprawki
- Wpis o niskim poziomie baterii w „Aktualnych problemach” podaje nazwę urządzenia i pomieszczenie, a podpowiedzi „Co zrobić” są zapisane poprawnie. W „Do uzupełnienia” czujnik temperatury zewnętrznej jest opisany nazwą z Home Assistant, a nie nazwą techniczną.

### Po aktualizacji
- Nic do zrobienia.

## 1.15.13 — 20 listopada 2026

### Nowe
- Ładowanie magazynu z sieci z ochroną przyłącza: nowy krok kreatora „Przyłącze do sieci” (przyłącze 1- lub 3-fazowe, zabezpieczenie przedlicznikowe i moc umowna z faktury) — tanie ładowanie razem z poborem domu nie przekroczy zabezpieczenia.
- Ładowanie z sieci działa także z Victron ESS: MIGIELS korzysta z jednego wolnego miejsca w harmonogramie i ustępuje, gdy ładujesz ręcznie.
- Edytor harmonogramu ogrzewania pokazuje przy każdym obniżeniu, ile ≈ zł miesięcznie ono daje — albo że się nie opłaca — liczone z tego, jak szybko stygną Twoje pokoje.
- „Dodaj system” w Konfiguracji instalacji: ogrzewanie, ciepłą wodę albo energię dodasz w każdej chwili, bez przechodzenia całego kreatora.

### Ulepszenia
- Błąd kotła i przypomnienie o przeglądzie przychodzą dopiero wtedy, gdy się potwierdzą — chwilowy brak odczytu nie jest już usterką. Usterki techniczne trafiają domyślnie tylko do dorosłych.
- TRUE Zero Export: przy wyłączaniu sterowania kafel pokazuje, że dom wraca do sieci, a przywrócone automatyzacje nie są już pokazywane jako wyłączone. Po włączeniu sterowania kafel nie prosi już niepotrzebnie o uzupełnienie pomocnika zabezpieczenia, a chwilowy brak odczytu po starcie Home Assistant nie włącza Twoich automatyzacji obok sterowania MIGIELS.
- Komunikaty licencji są spokojne i rzeczowe: po wymianie sprzętu albo przywróceniu kopii MIGIELS działa bez zmian, a licencja odświeża się sama po połączeniu.

### Poprawki
- Kreator nie podsuwa już czujnika zasilania Raspberry Pi jako alarmu falownika, a taryfa „Nie wiem” nie prowadzi przez puste kroki.
- W „Taryfa i cena” na węższym ekranie kwoty nie nachodzą już na nazwę cennika.
- Sprostowanie do 1.15.12: podnoszenie temperatury wody w grzejnikach, gdy pokój nie dogrzewa się do nastawy, działa od 1.15.12 także w mrozy — wcześniej tylko powyżej 7 °C na zewnątrz. W opisie 1.15.12 było odwrotnie.

### Po aktualizacji
- Jeśli korzystasz z ładowania magazynu z sieci: uzupełnij w kreatorze krok „Przyłącze do sieci” (dane znajdziesz na fakturze za prąd). Do tego czasu ładowanie z sieci czeka — przypomni o tym powiadomienie i Diagnostyka.

## 1.15.12 — 18 listopada 2026

### Nowe
- TRUE Zero Export: gdy przekaźnikiem steruje już Twoja automatyzacja, wybierasz „Zostaw moją” albo „Zastąp” — MIGIELS wyłączy ją na czas sterowania i włączy z powrotem, gdy wyłączysz sterowanie albo usuniesz MIGIELS.

### Ulepszenia
- Gdy w czasie wyjazdu ktoś jest w domu, MIGIELS nie obniża temperatury i pokazuje to wprost: „Wyjazd wstrzymany — ktoś jest w domu, temperatura nie jest obniżana”. Obniżenie rusza samo, gdy dom będzie pusty.
- Gdy któryś pokój nie dogrzewa się do nastawy, MIGIELS podnosi temperaturę wody w grzejnikach przy każdej pogodzie — także w mrozy, a nie tylko powyżej 7 °C (przy włączonym sterowaniu, najwyżej o 6 °C ponad krzywą grzewczą).
- Powiadomienia MIGIELS mówią w tytule, co się stało (np. „Błąd kotła”, „Brak prądu z sieci”), wskazują, który administrator ma szczegóły, a podsumowania dnia, tygodnia i miesiąca są czytelnie podzielone na linie.
- Przy awarii sieci wskazówkę „Co zrobić” dostają dorośli domownicy, a dzieci tylko informację o tym, co się stało.
- Porównanie taryf odróżnia taryfę URE od cennika standardowego sprzedawcy i mówi, czego porównanie nie obejmuje.

### Poprawki
- Zmiany w ustawieniach (np. harmonogram ogrzewania) nie przepadają już przy chwilowym przeciążeniu — MIGIELS ponawia zapis, a gdy się nie uda, strona pokazuje ustawienia, które naprawdę są zapisane.
- Ładowanie i rozładowanie magazynu „dzisiaj” nie jest już liczone podwójnie, gdy falownik zeruje swoje liczniki o północy.
- TRUE Zero Export odłącza dom od sieci tylko przy świeżych danych z falownika, a krótkie mignięcie błędu przy działającej sieci trafia wyłącznie do Diagnostyki.
- Po nocnej awarii sieci powiadomienie „Sieć wróciła” przychodzi rano i nie zostawia na telefonie przypiętego „Sieć odłączona”.

### Po aktualizacji
- Nic do zrobienia.
