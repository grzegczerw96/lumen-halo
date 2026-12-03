# Lumen Halo

Strona koncepcyjna fikcyjnych słuchawek Lumen Halo (ceramika, aluminium i dzianina). Jedna długa strona z modelem 3D zbudowanym w kodzie, który przy przewijaniu przechodzi przez sekcje, a w finale zamienia się w piórko. Działa od telefonu do szerokiego ekranu.

Strona: https://grzegczerw96.github.io/lumen-halo/

## Sekcje

| Sekcja | Co się dzieje |
|---|---|
| Start | zdjęcie słuchawek i tytuł; 3D wczytuje się dopiero po pierwszym ruchu czytelnika |
| Design | model jak lupa: pięć zbliżeń na cechy (poduszki, pierścień, muszla, pałąk, ramię) |
| Konfiguracja | kolor (Kreda, Piasek, Grafit) zmienia się z przewijaniem, wybór etui, cena; na telefonie pasek z ceną |
| Użytkowanie | dzień od rana do nocy, tło od białego do czarnego, czas pracy baterii |
| Dane techniczne | model rozkłada się na części, obok tabela danych; na telefonie pełna lista w arkuszu od dołu |
| Kontakt | umówienie odsłuchu i formularz (nic nie wychodzi ze strony); słuchawki obracają się i zamieniają w piórko |
| Stopka | piórko opada na napis „Lumen Halo” |

## Uruchomienie

Dowolny serwer HTTP w tym folderze, np. `python -m http.server 5185`, potem http://localhost:5185/. Moduły JavaScript nie działają z `file://`, więc potrzebny jest serwer.

Dopiski w adresie: `?sprawdz` pokazuje w rogu odstęp modelu od tekstu i liczbę klatek, `?debug` udostępnia stan strony w konsoli (`window.__lumen`, `window.__box()`), `?reduce` wymusza ograniczony ruch.

## Co gdzie jest

- `index.html` — przekierowanie na `lumen.html`
- `lumen.html` — cała strona: treść i cały CSS
- `js/lumen.js` — rdzeń bez three.js: przypięcia sekcji, menu, konfigurator, stan modelu z przewijania
- `js/lumen-3d.js` — płótno 3D, wczytywane dopiero po starcie strony; `js/halo-worker.js` liczy model w osobnym wątku
- `js/halo-model.js` — model słuchawek w kodzie (geometria, materiały); `js/knit.js` — tekstury dzianiny; `js/palettes.js` — kolory
- `js/feather.js` — piórko z finału; `js/sprawdz.js` — tryb `?sprawdz`
- `fonts/` — Geist (licencja OFL, `fonts/OFL.txt`)
- `img/` — zdjęcie Startu: `hero.webp` i węższy kadr na telefon `hero-m.webp`
- three.js 0.170, GSAP 3.12.5 (ScrollTrigger) i Lenis 1.1.13 są ładowane z CDN

Produkt, ceny i dane są fikcyjne.
