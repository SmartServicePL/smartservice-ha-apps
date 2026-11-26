# Smart Service HA — historia zmian

## 1.9.36 — 21 listopada 2026

### Ulepszenia
- W Pomoc i konto → Konto widać, gdy licencja MIGIELS jest przypisana do innego urządzenia albo została przeniesiona — z drogą do panelu klienta.
- Smart Service HA potwierdza urządzenie dla licencji MIGIELS.

### Po aktualizacji
- Nic do zrobienia.

## 1.9.35 — 21 listopada 2026

### Nowe
- W Pomoc i konto → Kopia zapasowa nowa część „Gdy sprzęt HA padnie”: co w Twoim domu działa samo, co sprawdzić ręcznie i jak krok po kroku przywrócić dom na nowym sprzęcie.
- Oświetlenie w pokoju bez czujnika jasności samo uczy się, kiedy jest za ciemno — z jasności na zewnątrz i z Twoich ręcznych zapaleń; zmianę progu widać w karcie modułu.

### Ulepszenia
- Gdy czujnik jasności przestaje wysyłać odczyty, autonaprawa Smart Service HA sama próbuje go odświeżyć, a moduł oświetlenia w tym czasie korzysta ze stacji pogodowej i słońca.
- Usterki robota, kosiarki, kuwety, karmnika i brak wody w podlewaniu pojawiają się tylko wtedy, gdy są potwierdzone — chwilowy brak łączności nie jest już zgłaszany jako awaria.
- Karta robota pokazuje prawdziwy poziom zabrudzenia i próg dnia zależny od liczby osób w domu, a „Dlaczego” zgadza się z tym, co robot naprawdę robi.

### Poprawki
- Po aktualizacji nie powstają już zdublowane pomocniki „— powód decyzji”, a te, które powstały wcześniej, są sprzątane same. Oświetlenie „Tylko gaś” nie przygasza już lamp przed zgaszeniem.

### Po aktualizacji
- Nic do zrobienia.

## 1.9.34 — 20 listopada 2026

### Nowe
- Kopie zapasowe Home Assistant mogą trafiać na Twój Dysk Google: w Pomoc i konto → Kopia zapasowa kliknij Dysk Google na liście „Automatyczne kopie” — Smart Service HA sam doinstaluje, co potrzebne, a potem otworzy się tylko okno Google. Obok są „Połącz ponownie” i „Odłącz Dysk Google” (kopie zapisane na Dysku zostają).
- W Pomoc i konto przycisk „Sprawdź licencję teraz” od razu odświeża licencję MIGIELS, bez czekania na kolejne sprawdzenie.
- Alarm może uzbrajać się na noc według własnych godzin — w Bezpieczeństwie pod „Uzbrajaj na noc” wybierasz „Jak cisza nocna domu” albo „Własne godziny” (od–do), a rano alarm sam się rozbraja o wybranej godzinie.

### Ulepszenia
- Obecność domowników jest pewniejsza: liczy się to, co ostatnio pokazało, gdzie jest osoba — telefon albo Wi-Fi domu — a przy osobie pojawia się „Sugerowane urządzenie” z routera do przypisania jednym kliknięciem.
- W domu bez zwierząt ruch w pokojach potwierdza, że ktoś jest w domu, także domownik bez telefonu, więc ogrzewanie nie obniża się przy kimś w domu.
- W module oświetlenia widać teraz, dlaczego światło się zapaliło albo zgasło, a jasność na zewnątrz Smart Service HA bierze najpierw ze stacji pogodowej (po zachodzie słońca zawsze uznając, że jest ciemno), zachowując progi ustawione przez Ciebie.

### Poprawki
- Modułów możesz dodać, ile chcesz — zniknął limit 16, przez który „Dodaj” było wyszarzone. Pralka, suszarka i rolety zostają po jednej na dom.

### Po aktualizacji
- Nic do zrobienia.

## 1.9.33 — 20 listopada 2026

### Nowe
- Doświetlanie za dnia: lampy ze ściemnianiem świecą tylko tyle, ile brakuje światła (5–55 %), a nie pełną mocą.
- Robot sprzątający wybiera pory, gdy nikogo nie ma w domu albo dzieci są w szkole (plan lekcji), nie rusza tuż po czyimś powrocie ani po restarcie Home Assistant, a przy kuwecie sprząta najwyżej 2 razy na dobę.

### Ulepszenia
- Schody i korytarze po zmroku: ciemność rozpoznawana jest także z czujnika światła na zewnątrz, więc światło innej lampy nie blokuje już zapalenia; noc w pomieszczeniu liczona jak cisza nocna domu albo według własnych godzin.
- Obecność: telefon w domu, który od ponad 6 godzin nie podaje położenia, jest pokazany jako „brak lokalizacji” i dalej liczy się jako „w domu”; po dobie stan domu to „niepewne”, a ogrzewanie nie jest wtedy obniżane.
- Sygnał życia sprawdza także sam Home Assistant i jest proponowany w konfiguratorze alarmu.
- Zmiany ustawień modułów zrobione w Home Assistant nie przepadają — panel je przejmuje.
- Powiadomienia: dzieci dostają tylko informację i ostrzeżenia o zagrożeniu, usterki techniczne trafiają domyślnie do dorosłych, a w „Dzieci” wybierzesz odbiorców także w domu z dziećmi. Rodzice dostają pilne powiadomienie, gdy telefon dziecka w drodze do szkoły nie podaje położenia.
- Usterki czujników, robota i kuwety zgłaszane są dopiero po potwierdzeniu — bez fałszywych alarmów po restarcie albo aktualizacji.
- Zakładka MIGIELS mówi, że MIGIELS się uruchamia albo jest zatrzymany, i pozwala go uruchomić; „Mój bank” dziecka pokazuje ocenę i przedmiot.

### Poprawki
- Robot i kosiarka Worx opisują błędy zwykłymi słowami, a komunikaty nawadniania i kosiarki nie zaśmiecają już powiadomień Home Assistant.
- Edycja modułu w ustawieniach nie zamyka się już, gdy w tle trwa aktualizacja, a niezapisane zmiany nie przepadają.
- Żarówki, które przy włączeniu z ustawioną jasnością zostawały zgaszone, zapalają się teraz zawsze, a lampy zapalają się także wtedy, gdy czujnik pokazuje jasność równą progowi.

### Po aktualizacji
- Nic do zrobienia.

## 1.9.32 — 18 listopada 2026

### Ulepszenia
- Powiadomienia mówią w tytule, co się stało (np. „Pranie zakończone”, „Awaria czujnika”) — także od robota, kosiarki, nawadniania i dzieci — a w osobnej linii podpowiadają, co zrobić.
- Gdy robot sprzątający wstrzyma sprzątanie, Smart Service HA sam próbuje je wznowić po 1, 5 i 10 minutach.
- Domownicy → Obecność pokazuje, kto teraz sprawia, że dom jest uznany za zajęty i skąd to wiadomo, a po 3 dobach bez zmiany lokalizacji ostrzega.
- Oświetlenie w trybie „Jak cisza nocna domu” i nocne uzbrajanie alarmu kierują się godzinami ciszy nocnej, a nie tylko przełącznikiem „Dobranoc”.
- Gdy usuniesz MIGIELS, Smart Service HA sam włączy z powrotem automatyzacje przekaźnika, które MIGIELS wyłączył przez „Zastąp”.

### Poprawki
- Kreator modułów po wyborze przechodzi do następnego kroku, a lista lamp nie przewija się już na górę.
- Nowa instalacja: ustawienia MIGIELS w Smart Service HA otwierają się od razu na pierwszej konfiguracji, zamiast zatrzymywać się na „Przygotowuję ustawienia…”.

### Po aktualizacji
- Nic do zrobienia.
