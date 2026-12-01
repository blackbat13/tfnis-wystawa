# Kontroler RhythmDJ

> **Autorski kontroler do rytmicznych gier w stylu DJ-skim**

![Kontroler RhythmDJ – podświetlany gramofon, klawisze w trzech kolorach i panel z klawiaturą przed monitorem z grą](../assets/kontroler-rhythmdj.jpg)

---

## O Projekcie

**Kontroler RhythmDJ** to własnoręcznie zbudowany kontroler do gier rytmicznych, wzorowany na automatach do gier w stylu DJ-skim, które od lat cieszą się popularnością w salonach gier. Gracz ma do dyspozycji **gramofon do scratchowania** i **7 klawiszy**, którymi trafia w nuty spadające na ekranie w rytm muzyki.

Gry rytmiczne sprawdzają przede wszystkim wyczucie rytmu, czyli **timing**: im dokładniej naciśniesz klawisz w momencie, gdy nuta dotrze do linii, tym wyższą dostaniesz ocenę. Kontroler współpracuje z grą **beatoraja**, darmowym odtwarzaczem gier rytmicznych z otwartym kodem źródłowym. Gra korzysta z utworów w formacie BMS, które tworzy społeczność muzyków i projektantów poziomów, więc do wyboru jest mnóstwo oryginalnej muzyki na różnych poziomach trudności.

### Idealne do:

- Fanów gier rytmicznych i muzyki elektronicznej
- Ćwiczenia refleksu, koordynacji i poczucia rytmu
- Pokazów i festiwali nauki
- Rywalizacji o najlepszy wynik

---

## Główne Cechy

### Kontroler

- **Gramofon (scratch)** z podświetlanym pierścieniem LED
- **7 podświetlanych klawiszy** gry
- 2 przyciski funkcyjne
- Klawiatura numeryczna
- Solidna, modułowa obudowa

### Rozgrywka

- Nuty spadają w kolumnach, każda kolumna to inny klawisz lub gramofon
- **Scratch**: obrót gramofonu w odpowiednim momencie
- **Długie nuty**: klawisz trzeba przytrzymać, a gramofonem kręcić przez cały czas trwania nuty
- Ocena każdego trafienia i końcowy wynik po utworze
- Utwory na różnych poziomach trudności, także dla początkujących

---

## Minimalne Wymagania Systemowe

### Sprzęt

| Komponent | Wymaganie |
|-----------|-----------|
| **Procesor** | Intel Core i5-9400 / AMD Ryzen 5 3600 (rekomendowany Intel Core i5-12400 / AMD Ryzen 5 5600) |
| **Karta graficzna** | NVIDIA GeForce RTX 2060 (rekomendowana RTX 3050 / RTX 3060) |
| **RAM** | Minimum 8 GB (rekomendowane 16 GB) |
| **Dysk** | SSD 256 GB, minimum 10 GB na utwory BMS |
| **Ekran** | Monitor z niskim opóźnieniem, najlepiej 120/144 Hz (bez telewizora z przetwarzaniem obrazu) |
| **Dźwięk** | Przewodowe słuchawki lub głośniki (Bluetooth psuje timing) |
| **Kontroler** | Kontroler RhythmDJ podłączony przez USB |

### Oprogramowanie

- **System operacyjny**: Windows 10 lub Windows 11 (64-bit)
- **Java**: 64-bitowa Java z JavaFX (np. Liberica JDK Full)
- **Gra**: beatoraja ([https://github.com/exch-bms2/beatoraja](https://github.com/exch-bms2/beatoraja))
- **Dźwięk**: tryb WASAPI exclusive lub ASIO
- **Uprawnienia**: konto z uprawnieniami administratora (instalacja Javy, gry i sterowników, konfiguracja niskich opóźnień dźwięku, wyłączenie usypiania i aktualizacji na czas pokazu)

### Zalecane Warunki

- Kontroler na stabilnym stole, żeby nie przesuwał się przy scratchowaniu
- Ekran na wprost gracza, na wysokości wzroku
- W głośnym otoczeniu słuchawki lub głośniki ustawione blisko gracza
- Przed pokazem kalibracja opóźnienia (judge offset) w beatoraja na docelowym monitorze i sprzęcie audio

---

## Jak Grać?

1. Wybierz utwór z listy (na początek polecamy poziom dla początkujących)
2. Obserwuj nuty spadające na ekranie
3. Naciśnij odpowiedni klawisz lub zakręć gramofonem, gdy nuta dotrze do linii
4. Przytrzymuj klawisze lub kręć scratchem przy długich nutach
5. Po utworze sprawdź swoją ocenę i spróbuj ją poprawić!

---

## Technologia

Projekt wykorzystuje:

- **Arduino Pro Micro**: mikrokontroler w kontrolerze
- **Przyciski z podświetleniem LED**: klawisze gry
- **Enkoder obrotowy**: odczyt obrotu gramofonu
- **Druk 3D**: obudowa kontrolera
- **beatoraja**: wieloplatformowa gra rytmiczna open source napisana w Javie (licencja GNU GPL v3)
- **BMS**: format utworów tworzonych przez społeczność

---

## Autor projektu

Mateusz Kamiński - [GitHub](https://github.com/Mathisplay)

---

*Kontroler RhythmDJ: poczuj rytm w palcach!*
