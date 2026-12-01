# The Old Man – opowieść, która nabiera głosu i obrazu

> **Podaj pomysł na historię, a The Old Man zamieni go w wieloscenową opowieść z narracją, muzyką, dźwiękami i animowaną oprawą.**

![Ilustracja tawerny z The Old Man – miejsce, w którym zaczyna się opowieść](../assets/the-old-man-tavern.jpg)

## Czym jest The Old Man?

W tawernie przy kominku czeka stary bajarz. Wystarczy podsunąć mu pomysł — na przykład historię o latarniku, który podczas burzy spotyka tajemniczego gościa — i wybrać jej długość. Aplikacja zaplanuje opowieść, podzieli ją na sceny i przygotuje do słuchania.

**The Old Man** to desktopowy storyteller, który łączy generowanie tekstu z syntezą mowy i dźwięku. Każda gotowa historia otrzymuje własną narrację, muzykę dopasowaną do nastroju scen, dźwięki otoczenia oraz efekty zsynchronizowane z wydarzeniami. Jeśli włączysz opcjonalne generowanie ilustracji, sceny zyskają również obrazy.

## Jak powstaje opowieść?

1. **Wybierasz temat i długość** — krótka historia ma 3 sceny, średnia 5, a długa 8.
2. **Model układa plan** — określa tytuł, bohaterów i kolejne sceny, a potem pisze je po kolei.
3. **Postacie otrzymują głosy** — narrator i bohaterowie są przypisywani do dostępnych głosów, a tekst każdej sceny zamienia się w nagranie.
4. **Powstaje oprawa dźwiękowa** — aplikacja przygotowuje muzykę, zapętlone odgłosy tła i efekty, takie jak grzmot, kroki czy trzask ognia.
5. **Sceny ożywają w odtwarzaczu** — zmieniające się kolory, animowane drobiny i efekty wizualne towarzyszą narracji oraz dźwiękom.

Gotową historię można odtworzyć ponownie, przewijać i przechowywać w bibliotece. Można ją także wyeksportować lub zaimportować na innym komputerze.

## Co wyróżnia projekt?

- **Historie na podstawie własnego pomysłu** — od baśni i fantasy po spokojne opowieści na dobranoc.
- **Sceny z własnym nastrojem** — zmieniają się paleta barw, muzyka i tło dźwiękowe.
- **Bohaterowie z głosem** — dialogi są przypisane do postaci, a głosy dobierane na podstawie ich cech.
- **Dźwięk i obraz zsynchronizowane z fabułą** — zdarzeniom w tekście mogą towarzyszyć efekty dźwiękowe i wizualne.
- **Własna biblioteka opowieści** — historie są zapisywane lokalnie i można je przenosić przez eksport oraz import.
- **Kontrola nad odsłuchem** — osobne suwaki głośności narracji, muzyki i odgłosów otoczenia.

## Prywatność i sposoby działania

Domyślna konfiguracja korzysta z lokalnego modelu językowego **Ollama** oraz, w systemie Windows, z wbudowanych głosów syntezatora mowy. Muzyka i efekty dźwiękowe mogą być generowane lokalnie, bez wysyłania zapytań do zewnętrznego dostawcy. Historie i pliki audio są przechowywane na komputerze użytkownika.

Można też skonfigurować usługi online, takie jak Venice AI, API zgodne z OpenAI czy ElevenLabs. W takim przypadku tekst opowieści lub dane potrzebne do syntezy są przesyłane do wybranego dostawcy. Generowanie ilustracji scen jest opcjonalne, domyślnie wyłączone i wymaga skonfigurowania usługi Venice.

## Orientacyjne wymagania sprzętowe

Poniższe wartości są zaleceniami dla typowej konfiguracji, a nie formalną specyfikacją producenta. W wariancie lokalnym przyjęto domyślny model **Llama 3.1 8B** uruchamiany przez Ollamę. Wariant online nadal wymaga komputera do uruchomienia aplikacji, odtwarzania i przechowywania opowieści — przenosi do API obliczenia modeli, syntezę mowy i generowanie dźwięku.

| Komponent | Modele lokalne (Ollama + Llama 3.1 8B) | Wyłącznie API online |
|---|---|---|
| **System operacyjny** | 64-bitowy Windows, macOS lub Linux; lokalny głos SAPI jest dostępny w Windows | 64-bitowy Windows, macOS lub Linux |
| **Procesor (CPU)** | Co najmniej 4 rdzenie; nowszy procesor wielordzeniowy skróci czas generowania | Co najmniej 2 rdzenie; większość pracy wykonują zdalne usługi |
| **Pamięć RAM** | 16 GB zalecane; 8 GB może wystarczyć, ale ogranicza komfort pracy z modelem 8B | 8 GB |
| **Karta graficzna (GPU)** | Opcjonalna; zgodna karta może przyspieszyć lokalne działanie modelu. Bez niej model działa na CPU, zwykle wolniej | Nie jest wymagana; wystarczy zintegrowana grafika |
| **Wolne miejsce na dysku** | Około 10 GB na aplikację, model (około 5 GB) i pliki historii; kolejne opowieści zajmują dodatkowe miejsce | Około 5 GB na aplikację i pliki historii; kolejne opowieści zajmują dodatkowe miejsce |
| **Internet** | Potrzebny do instalacji i pobrania modelu; potem generowanie tekstu i dźwięku może działać lokalnie | Wymagany podczas korzystania z usług; potrzebne są konta, klucze API i mogą obowiązywać opłaty dostawców |
| **Dźwięk** | Głośniki lub słuchawki do odsłuchu | Głośniki lub słuchawki do odsłuchu |

## Technologie

- **JavaScript i Electron** — aplikacja desktopowa i jej interfejs.
- **Modele językowe** — lokalnie przez Ollama lub opcjonalnie przez skonfigurowane API.
- **Synteza mowy (TTS)** — głosy Windows SAPI lub skonfigurowane usługi online.
- **Generowanie dźwięku** — lokalny syntezator proceduralny albo opcjonalna usługa ElevenLabs.
- **Web Audio API i Canvas** — odtwarzanie narracji, muzyki i efektów oraz animacje w odtwarzaczu.
- **Venice Seedream** — opcjonalne generowanie ilustracji scen.

## Kod źródłowy i uruchomienie

Projekt jest open-source na licencji MIT. Kod, instrukcja instalacji i szczegóły konfiguracji są dostępne w repozytorium:

> **[The Old Man na GitHubie](https://github.com/blackbat13/TheOldMan)**

Aplikację można uruchomić poleceniami `npm install` i `npm start`. Do generowania nowych historii potrzebny jest skonfigurowany model językowy, na przykład lokalny Ollama. Dostępny jest również tryb demonstracyjny z przykładową historią, niewymagający modelu.

## Autor projektu

Damian Kurpiewski - [GitHub](https://github.com/blackbat13) - [Strona osobista](https://blackbat13.github.io/)

---

*The Old Man — usiądź przy kominku i posłuchaj, dokąd zaprowadzi Cię wyobraźnia.*
