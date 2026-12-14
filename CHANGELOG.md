# Changelog

## 0.12.3-sv.9 — musikflik

- Ny flik **Musik** när `music_page` finns i konfigurationen. Styr Music Assistant-spelarna: "Spelas nu" med omslag, titel, artist, föregående/spela/nästa och volym (dra i sidled), gruppering med andra högtalare (media_player.join/unjoin), alla högtalare med egen volym och spela/paus, samt favoriter (spellistor, radio och album markerade som favorit i Music Assistant) som spelas på vald högtalare.
- `music_page.players` (valfri lista) väljer högtalare, annars visas alla Music Assistant-spelare. `music_page.favorites` (valfri) ger en egen favoritlista, annars hämtas favoriterna med `music_assistant.get_library`. `favorite_types`, `limit`, `max_favorites` och `config_entry` är valfria.
- Utan `music_page` syns ingen musikflik, så andra dashboards påverkas inte.

## 0.12.3-sv.8 — jordglob

- Ny konfiguration `orb`: `globe` byter den lila orben på startsidan mot en roterande jordglob i palettens färger (blått hav och ljusa kontinenter i ljust läge, mörkblått hav och orange kontinenter i mörkt läge). `classic` ger tillbaka orben. `globe` är standard med `palette: homekit`. Klick på jordgloben gör samma sak som på orben.

## 0.12.3-sv.7 — termostatbåge till satt temperatur

- Ny konfiguration `dial_fill`: `target` fyller termostatbågen upp till satt temperatur, `current` (som förut) till aktuell. `target` är standard med `palette: homekit`. Avstängd termostat har tom båge i `target`-läget.
- Rättning: bågen ritades inte alls på flikar där samma gradient-id låg i en dold flik först (t.ex. Klimat). Varje termostat har nu eget id.

## 0.12.3-sv.6 — ljusstyrka i HomeKit-stil

- Ny konfiguration `light_slider`: `fill` gör hela lampkortet till reglage. Kortet fylls gult efter ljusstyrkan och man drar i sidled direkt på kortet (relativt, som i Apples Hem-app). Tryck öppnar detaljer som förut, strömknappen fungerar som förut och lodrät rörelse scrollar sidan. Tangentbord och skärmläsare använder ett dolt vanligt reglage.
- `fill` är standard när `palette: homekit` är satt. `light_slider: range` ger tillbaka den gamla slidern.

## 0.12.3-sv.5 — HomeKit-palett

- Ny konfiguration `palette: homekit`: färger i stil med Apples Hem-app (systemgrå bakgrund med varm/blå ton, vita platta kort, orange accent, gula tända lampor, SF-typsnitt där det finns). Fungerar i både ljust och mörkt läge (svart bakgrund, mörkgrå kort). Utan `palette` ser kortet ut som förut.
- Ny konfiguration `storage_id`: tema, flikval och prisdiagramval sparas per dashboard i stället för delat, så att två dashboards med Aura-kortet inte påverkar varandra.

## 0.12.3-sv.4 — elpris som stapeldiagram

- Energi → Mätare: nytt kort "Elpris idag och imorgon" med en stapel per kvart (eller timme), färgad från grönt (billigt) till orange (dyrt). Passerade kvartar tonas ned och den aktuella markeras. Välj 15 min / 60 min och Idag / Imorgon / 2 dagar; tryck i diagrammet för att se priset för en viss tid. Visar snittpris, lägsta och högsta med tid. Valen sparas per enhet.
- Konfiguration `energy_page.price_chart`: en sensor med prislistor i attributen (`raw_today`/`raw_tomorrow`, `today`/`tomorrow`, `prices`, `data` …), eller den inbyggda Nord Pool-integrationen (`nordpool: {config_entry, area}`) räknad till totalpris med `vat`, `markup` och `extra_entities` (t.ex. nätavgift och energiskatt i öre).

## 0.12.3-sv.3 — känns som

- Väder: "Känns som" under temperaturen och i rubriken. Tar `apparent_temperature` från väderentiteten om den finns, annars en egen sensor (`feels_like_entity`), annars beräknad: vindavkylning (samma formel som SMHI) under 10 °C och Steadmans apparent temperature från 27 °C.

## 0.12.3-sv.2 — elpris i kronor

- Elpriset visas i entitetens egen valuta: SEK → "3,82 kr/kWh" (tidigare hårdkodat "p/kWh", brittiska pence). EUR visas som c/kWh, GBP som p/kWh. Kostnader i SEK visas som "221,67 kr".

## 0.12.3-sv.1 — svensk fork

- **Svenska** som nytt språk (ordlista `SV`, datum och tal i `sv-SE`, svensk sortering och vindriktningar). Väljs automatiskt när HA-profilen är svensk (även norska/danska), eller med `language: sv`. Saknas en svensk översättning visas engelska.
- Språkväljaren i Inställningar: Som i Home Assistant, Svenska, English. Polska finns kvar i koden men visas inte i väljaren.
- **F1 borttaget**: fliken, chippet på startsidan, F1 Sensor-koden, bilbilden och dess CSS (kortet krympte från 268 kB till ~224 kB).
- **Snabbval kan vara skript**: `scenes:` tar nu även `script.*` (körs med `script.turn_on`), inte bara `scene.*`.
- Demo: `?lang=sv` visar demohuset med svensk text.

## 0.12.3 — poprawki z drugiego audytu

- Kliknięcie w trakcie animacji nie może już nacisnąć wyszarzonego przycisku; „+/−” nic nie wysyła do wyłączonego albo niedostępnego termostatu.
- Ochrona: tytuł i podpis banera wynikają z jednego stanu (bez „Alarm!” nad „nie ma alarmów”); niedostępna centrala liczy się jako brak odczytu („Niepełne dane”).
- Ogrzewanie: podsumowanie kuli i jej nastrój reagują na główny termostat, nie na każdą głowicę („Pokoje proszą o ciepło”); niedostępna encja kotła pokazuje „Brak odczytu” zamiast „Czuwa”.
- F1: „1 dzień” w odliczaniu.
- Clicks during the enter animation can no longer hit disabled buttons; +/− never sends to an off or unavailable thermostat. Security banner title and subtitle come from one state; an unavailable alarm panel counts as no reading. Orb summary follows the main thermostat; an unavailable boiler shows "No reading".

## 0.12.2 — poprawki z audytu

- Ochrona: uruchomiony alarm centrali ma pierwszeństwo w głównym banerze; przy czujnikach bez odczytu baner pokazuje „Niepełne dane” (pomarańczowy), a nie „Wszystko w porządku”.
- Termostaty: każdy ma własne odliczanie wysyłki — szybka zmiana dwóch termostatów nie gubi już pierwszej nastawy.
- Dom: „grzeje” tylko wtedy, gdy grzeje termostat z kafelka; gdy ciepła chcą inne pokoje (głowice), napis „pokoje proszą o ciepło”.
- Ogrzewanie: wiersz „Pokoje proszą o ciepło”, informacja, z czego wynika stan kotła (bez encji `boiler`), nowa opcja `heating_page.pump` (encja pompy obiegowej).
- Kafelki są klikalne od razu po wejściu na zakładkę, także w trakcie animacji wyłaniania.
- Security: a triggered alarm panel now wins in the main banner; offline sensors show "Incomplete data". Thermostats: quick changes on two thermostats no longer drop the first one. Home: "heating" only when the main thermostat heats, otherwise "rooms calling for heat". Tiles are clickable during the enter animation.

## 0.12.1 — poprawka menu zakładek

- Naprawione „zawieszanie się” menu: bez kiosk-mode, po pierwszej zmianie zakładki karta przewijała się pod pasek Home Assistanta i nie dało się kliknąć kolejnej zakładki. Teraz karta zatrzymuje się pod paskiem HA.
- Fixed tabs getting "stuck": without kiosk-mode, switching tabs scrolled the card under the Home Assistant header, so the next tab could not be clicked.

## 0.12.0 — kamery w pokojach

- Kamery w pokojach: podgląd z kamery (odświeżany co 30 s), stuknięcie otwiera obraz na żywo w HA. W trybie automatycznym kamery z obszarów pojawiają się same, w pokoju i na zakładce Ochrona; we własnej konfiguracji lista `cameras` w pokoju albo `entity` w `security_page.cameras`.
- Cameras in rooms: live snapshot tiles (refreshed every 30 s), tap for the live view. In zero-config mode cameras from your areas show up automatically in their room and on Security; in your own config use `cameras` in a room or `entity` in `security_page.cameras`.
- Demo: dwie przykładowe kamery.

## 0.11.0 — kosze bez integracji

- Własny harmonogram odbioru odpadów: `bins.schedule` z kolorem, rodzajem, pierwszym odbiorem i co ile dni (`every` / `weeks`) albo listą dat. Działa bez Waste Collection Schedule i bez API gminy; można łączyć z integracją. Przykład: `examples/bins.yaml`.
- Own bin schedule without any integration or council API: `bins.schedule` with colour, type, first date and `every` N days / `weeks`, or one-off `dates`.
- Kolory koszy także po polsku (czarny, żółty, niebieski…) i nowy kolor żółty (metale i tworzywa).

## 0.10.1 — przełącznik języka

- **Ustawienia → Język**: jak w Home Assistant, polski albo angielski. Wybór zapamiętuje urządzenie (jak motyw) i ma pierwszeństwo przed `language` z konfiguracji.
- **Settings → Language**: same as Home Assistant, Polski or English, remembered per device like the theme.
- Demo w całości po angielsku: wymyślony dom (pokoje, urządzenia, sceny, ochrona) zmienia język razem z kartą.

## 0.10.0 — English / po angielsku

- Interfejs po angielsku i po polsku. Karta bierze język z profilu użytkownika Home Assistanta (polski → polski, każdy inny → angielski); opcja `language: en` albo `pl` wymusza język. Daty, godziny i liczby w formacie wybranego języka.
- The card is now available in English. It follows the language of your Home Assistant profile (Polish → Polish, anything else → English); set `language: en` or `pl` to force one.
- Demo: `?lang=en` albo `?lang=pl` w adresie.
- Poprawne liczby mnogie („1 słaba bateria”, „22 światła”).

## 0.9.3 — poprawki z przeglądu HACS

- Karta nie zapisuje już konfiguracji pulpitu: zniknął przycisk „Zapisz w pulpicie”. Gotową konfigurację kopiujesz przyciskiem **Kopiuj** i wklejasz w edytorze pulpitu.
- Widoczność zakładek zapamiętuje przeglądarka na danym urządzeniu (jak motyw), dla każdego użytkownika. `hidden_tabs` w konfiguracji karty ustawia domyślne ukrycie dla wszystkich urządzeń.
- Jednostki i wartości z encji są zawsze bezpiecznie wstawiane do HTML (moc, temperatura podłogi, opady).

## 0.9.2 — dokumentacja i demo

- README po polsku i angielsku ze zrzutami każdej zakładki, opisem wszystkich opcji i FAQ.
- Demo w przeglądarce: https://krystianokris.github.io/aura-domu/demo/
- Nowe przykłady: `minimal.yaml`, `rooms-and-devices.yaml`, `tabs.yaml`.
- Walidacja HACS i sprawdzanie karty w GitHub Actions.

## 0.9.1 — start bez konfiguracji

- Tryb automatyczny: bez listy `rooms` karta buduje pokoje z obszarów HA (światła, wentylatory, termostaty, multimedia, okna, wycieki, ruch, czad, oczyszczacze, temperatura i wilgotność z czujnika pokojowego); pomija encje diagnostyczne i ukryte.
- Automatyczna Ochrona (z bateriami czujników) i Ogrzewanie (termostaty grzewcze bez klimatyzatorów, jeden obieg na pokój, podłogówka osobno, główny termostat rozpoznany po integracji).
- Ustawienia → Gotowa konfiguracja: podgląd YAML, Kopiuj, Zapisz w pulpicie (administrator, potwierdzenie drugim stuknięciem).
- Temperatura pokoju nie jest brana z czujników drukarek, lodówek, podłogówek itp.

## 0.9.0 — pierwsze publiczne wydanie (beta)

- Zakładki: Dom, Pokoje, Klimat, Ogrzewanie, Pogoda, Energia, Ochrona, Kosze, F1, Ustawienia.
- Pokoje tylko z encji wpisanych w konfiguracji (`rooms`), z sekcjami Światła, Klimat, Multimedia, Czujniki, Urządzenia; tryb zapasowy z obszarów HA.
- Ogrzewanie: kocioł, obiegi, podłogówka, tryby Auto / Komfort / Eco / Boost z potwierdzeniem, czas pracy kotła z historii.
- Pogoda: animowana rysowana scena, prognoza godzinowa i dzienna; opady z prognozy na bieżącą godzinę, gdy stan główny ich nie pokazuje.
- Kosze: Waste Collection Schedule, kolory koszy, przypomnienie dzień przed odbiorem.
- F1: F1 Sensor, odliczanie, plan weekendu, podium, klasyfikacje, tor, pogoda, tryb na żywo, tryb bez spoilerów.
- Ustawienia: motyw, włączanie i wyłączanie zakładek (`hidden_tabs`), wyjście do ustawień HA (działa z kiosk-mode).
- Efekt wejścia: kafelki wyłaniają się z wklęsłych dołków; wyłączony przy „ogranicz animacje” w systemie.
- Pasek zakładek przewija się na wąskich ekranach.
