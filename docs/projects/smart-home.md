# Smart Home

> **Interaktywny symulator inteligentnego domu**

![Smart Home – makieta domu z oświetlonymi pokojami i bramą wjazdową obok monitora z panelem sterowania](../assets/smart-home.jpg)

---

## O Projekcie

**Smart Home** to makieta domu jednorodzinnego z prawdziwymi czujnikami, oświetleniem i ruchomymi elementami, którą sterujesz z kolorowego panelu na ekranie. Jednym kliknięciem zapalisz światło w wybranym pokoju, otworzysz bramę wjazdową, uzbroisz alarm albo sprawdzisz temperaturę i wilgotność w domu. Projekt pokazuje w miniaturze, jak działają systemy automatyki domowej, które coraz częściej trafiają do prawdziwych mieszkań.

Makieta odwzorowuje kilka pomieszczeń (salon, kuchnię, sypialnię, korytarz i łazienkę) oraz ogród z oświetleniem i bramą wjazdową. Każdą zmianę widać od razu na makiecie i w dzienniku zdarzeń na ekranie.

### Idealne do:

- Nauki o automatyce, elektronice i Internecie Rzeczy (IoT)
- Pokazów i festiwali nauki
- Zajęć z programowania mikrokontrolerów
- Poznania możliwości inteligentnego domu przed urządzaniem własnego mieszkania

---

## Główne Cechy

### Sterowanie Domem

- Włączanie i wyłączanie światła w **6 strefach**: salon, kuchnia, sypialnia, korytarz, łazienka i ogród
- Sterowanie telewizorem, oknami, drzwiami wejściowymi i **bramą wjazdową**
- Okna, drzwi i brama **fizycznie się otwierają i zamykają** na makiecie
- **Natychmiastowa informacja zwrotna**: stan każdego urządzenia widać na panelu

### Pomiary i Czujniki

- Temperatura bieżąca oraz minimalna i maksymalna
- Wilgotność powietrza
- Poziom wody w basenie
- Odczyt **ultradźwiękowego czujnika odległości** przy wejściu do domu
- Czujnik ruchu

### Automatyka i Bezpieczeństwo

- **Akcje automatyczne**: dom sam reaguje na wykrycie ruchu lub zbliżenie się obiektu do czujnika odległości
- **System alarmowy** uzbrajany jednym przyciskiem

### Panel Sterowania

- Czytelny interfejs podzielony na kolorowe sekcje: Urządzenia, Akcje automatyczne, Komunikaty, Pomiary i Alarm
- Dziennik zdarzeń z datą i godziną każdej operacji

---

## Minimalne Wymagania Systemowe

### Sprzęt

| Komponent | Wymaganie |
|-----------|-----------|
| **Procesor** | Intel Core i3-10100 / AMD Ryzen 3 3100 (rekomendowany Intel Core i5-10400 / AMD Ryzen 5 3600) |
| **Karta graficzna** | NVIDIA GeForce RTX 2060 (rekomendowana RTX 2060 Super) |
| **RAM** | Minimum 8 GB (rekomendowane 16 GB) |
| **Dysk** | SSD 256 GB |
| **Ekran** | 1080p, z myszą lub dotykowy |
| **Sieć** | Wi-Fi lub Ethernet, ta sama sieć co makieta |

### Oprogramowanie

- **System operacyjny**: Windows 10 lub Windows 11 (64-bit)
- **Przeglądarka**: aktualny Chrome lub Edge (panel sterowania otwierany jako strona, najlepiej w trybie pełnoekranowym / kiosku)
- **Uprawnienia**: konto z uprawnieniami administratora (instalacja przeglądarki i sterowników, wyjątki w zaporze dla połączenia z makietą, wyłączenie usypiania i aktualizacji na czas pokazu)

### Zalecane Warunki

- Komputer z panelem ustawiony tuż obok makiety, żeby widz widział efekt kliknięcia
- Stabilne połączenie z makietą: najlepiej kabel lub osobny router zamiast zatłoczonego Wi-Fi na wydarzeniu
- Wolna przestrzeń przed czujnikiem ruchu i czujnikiem odległości, żeby automatyka nie włączała się przypadkiem
- Jedna osoba przy panelu w danym momencie

---

## Jak Korzystać?

1. Usiądź przy panelu sterowania
2. Wybierz urządzenie z listy i kliknij **Włącz** lub **Wyłącz**
3. Obserwuj makietę: zapalają się światła, otwierają się okna, drzwi i brama
4. Włącz akcje automatyczne i zbliż dłoń do czujnika przy wejściu

---

## Technologia

Projekt wykorzystuje:

- **Arduino**: mikrokontroler sterujący makietą
- **C++ i HTML**: oprogramowanie mikrokontrolera i panel sterowania w przeglądarce
- **Czujniki**: ultradźwiękowy czujnik odległości, czujnik ruchu, czujnik temperatury i wilgotności
- **Diody LED**: oświetlenie pomieszczeń i ogrodu
- **Serwomechanizm i napędy**: ruch bramy, okien i drzwi

---

## Autor projektu

Patryk Kisielewski - [GitHub](https://github.com/kisielewski)

---

*Smart Home: cały dom w zasięgu jednego kliknięcia!*
