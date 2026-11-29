<div align="center">

<img src="smartservice_ha/logo.png" alt="Smart Service" width="250">

# Smart Service dla Home Assistant

### Home Assistant bez nauki.

Cały dom w jednym, prostym panelu: energia, ogrzewanie, bezpieczeństwo i codzienne sprzęty.<br>
Instalujesz jednym kliknięciem, a resztą zajmie się Smart Service.

<br>

[![Dodaj repozytorium do Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmartservice-ha-apps)

[![Smart Service HA](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FSmartServicePL%2Fsmartservice-ha-apps%2Fmain%2Fsmartservice_ha%2Fconfig.yaml&query=%24.version&label=Smart%20Service%20HA&color=1f6feb&style=flat-square)](smartservice_ha/CHANGELOG.md)
[![MIGIELS](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FSmartServicePL%2Fsmartservice-ha-apps%2Fmain%2Fmigiels_ha%2Fconfig.yaml&query=%24.version&label=MIGIELS&color=f97316&style=flat-square)](migiels_ha/CHANGELOG.md)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.10%2B-41bdf5?style=flat-square&logo=homeassistant&logoColor=white)
![Architektura](https://img.shields.io/badge/arch-aarch64%20%7C%20amd64-555?style=flat-square)

**Polski** · [English](README.en.md)

</div>

---

## Dlaczego Smart Service

<table>
<tr>
<td width="50%" valign="top">

### 🧭 Bez nauki
Prowadzi Cię kreator, krok po kroku. Nie musisz znać Home Assistant ani pisać automatyzacji.

</td>
<td width="50%" valign="top">

### 🏠 Wszystko lokalnie
Obliczenia i sterowanie odbywają się w Twoim Home Assistant, w Twoim domu.

</td>
</tr>
<tr>
<td valign="top">

### 🛡️ Najpierw podgląd
Każda automatyzacja sterująca zaczyna w podglądzie. Urządzeniami steruje dopiero wtedy, gdy włączysz to świadomie, osobno dla każdej.

</td>
<td valign="top">

### 🔁 Zawsze z powrotem
Wyłączenie sterowania przywraca bezpieczny stan albo stan sprzed włączenia. Twoje automatyzacje wracają same.

</td>
</tr>
</table>

---

## Aplikacje

<table>
<tr>
<td width="50%" valign="top" align="center">

<img src="smartservice_ha/icon.png" alt="" width="72">

### Smart Service HA

**Cały dom w prostym panelu.**<br>
Panel na telefon, moduły, bezpieczeństwo, integracje i pomoc.

[Lista zmian](smartservice_ha/CHANGELOG.md)

</td>
<td width="50%" valign="top" align="center">

<img src="migiels_ha/icon.png" alt="" width="72">

### MIGIELS

**Menedżer Instalacji Grzewczej i Energii.**<br>
Ogrzewanie, ciepła woda i energia z PV liczone na danych Twojego domu.

[Opis](migiels_ha/README.md) · [Lista zmian](migiels_ha/CHANGELOG.md)

</td>
</tr>
</table>

### Smart Service HA

| | |
|---|---|
| **Panel na telefon** | Każdy domownik ma swoje szybkie akcje, w wyborze i kolejności ustawionych przez administratora. |
| **Moduły** | Roboty sprzątające, oświetlenie, pralka i suszarka. Gdy robot wstrzyma sprzątanie uruchomione przez moduł (np. brak wody), Smart Service HA sam próbuje je wznowić. |
| **Bezpieczeństwo** | Alarm i Sygnał życia: gdy dom przestanie odpowiadać, wybrane osoby dostaną e-mail. |
| **Obecność** | Administrator widzi, czyj telefon albo Wi-Fi domu utrzymuje dom w trybie „ktoś jest w domu”. |
| **Powiadomienia** | Tytuł mówi, co się stało, a osobna linia podpowiada, co zrobić. |

### MIGIELS

| | |
|---|---|
| **Energia** | Produkcja PV, zużycie, sieć i magazyn na żywo. **Nadwyżka OZE dla grzałek** 230 V i DC (z banku energii), także przy Zero Export i pracy wyspowej. Grzałki biorą tylko bieżącą nadwyżkę z paneli. |
| **TRUE Zero Export** | Pewność, że energia nie trafi do sieci: dom odłącza się od sieci zewnętrznym rozłącznikiem (Deye) albo przełącznikiem w falowniku Victron, tylko na świeżych danych z falownika. Bez tego działa podgląd. |
| **Ogrzewanie** | Krzywa grzewcza, potrzeby pomieszczeń, głowice TRV i węzły cieplne Danfoss ECL. **Autopilot ciepła** obniża temperaturę tylko wtedy, gdy to się opłaca i rano zdąży dogrzać na czas. Włącza go administrator po próbie w danym domu. |
| **Wyjazd** | Obniża temperaturę pod nieobecność i wstrzymuje obniżenie, gdy ktoś jest w domu. |
| **Ciepła woda** | Temperatura zasobnika, praca grzałek, czas do celu i udział energii z OZE. |
| **Taryfy i ceny** | Ceny dynamiczne RCE z PSE oraz katalog taryf dystrybucyjnych polskich operatorów sieci, pobierany przez MIGIELS. |
| **MeteoFusion** | Prognoza pogody łącząca pomiar z Twojego domu z prognozami w Home Assistant. |

> Każda liczba w MIGIELS pochodzi z odczytu o znanej jakości. Szacunki są oznaczone „≈”, a brak danych jest pokazany wprost.

---

## Co nowego w 1.15.18

- **Jeden plan magazynu na całą dobę** z cen prądu: w każdej godzinie MIGIELS decyduje, czy ładować z sieci w najtańszej strefie, trzymać energię na droższe godziny (falownik Deye), czy zasilać dom z magazynu. Plan widać na wykresie w Prognozach.
- **TRUE Zero Export z falownikiem Victron:** MIGIELS odłącza dom od sieci przełącznikiem w falowniku, bez dodatkowego przekaźnika, tylko gdy magazyn ma zapas na noc i nigdy w ciszy nocnej.
- **TRUE Zero Export z falownikiem Deye** działa od razu po włączeniu, bez 14 dni czekania, a kafel mówi jednym zdaniem, dlaczego dom jest teraz na sieci albo na magazynie.
- **Ładowanie magazynu z sieci od pierwszego dnia:** dopóki MIGIELS nie pozna trafności prognoz Twojego domu, zostawia większy zapas na droższe godziny.
- **Diagnostyka** mówi, co wyłączyć, gdy falownik Deye ma włączony tryb „Off Grid”, i nie pokazuje już „Kocioł nie grzeje”, gdy kocioł pracuje.

Pełna lista zmian jest w każdej aplikacji, w zakładce „Dziennik zmian”.

## Instalacja

<table>
<tr>
<td valign="top">

1. Kliknij **Dodaj repozytorium do Home Assistant** (przycisk wyżej) albo zeskanuj kod QR.
2. Home Assistant zapyta o dodanie repozytorium. Kliknij **Dodaj**.
3. Przy **Smart Service HA** kliknij **Zainstaluj**, a potem **Uruchom**.
4. Dalej prowadzi Smart Service HA. MIGIELS zainstalujesz z niego jednym przyciskiem.

</td>
<td width="180" align="center" valign="top">

<img src=".github/qr-instalacja.svg" alt="Kod QR: dodaj repozytorium Smart Service do Home Assistant" width="160">

<sub>Zeskanuj telefonem albo wejdź na<br><b>smartservice.net.pl/ha</b></sub>

</td>
</tr>
</table>

<details>
<summary>Dodanie ręczne</summary>

**Ustawienia** → **Aplikacje** → **Zainstaluj aplikację** → menu **⋮** → **Repozytoria**, a następnie wklej:

```
https://github.com/SmartServicePL/smartservice-ha-apps
```

</details>

### Wymagania

- Home Assistant OS albo Supervised;
- 64-bitowy procesor: `aarch64` (np. Raspberry Pi 4/5) albo `amd64`;
- Home Assistant **2025.10** lub nowszy.

---

<div align="center">

**[smartservice.net.pl](https://smartservice.net.pl)** · [Panel klienta](https://panel.smartservice.net.pl) · [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

<sub>Korzystanie z oprogramowania na warunkach regulaminu Smart Service. © Smart Service Tczew. Wszelkie prawa zastrzeżone.</sub>

</div>

