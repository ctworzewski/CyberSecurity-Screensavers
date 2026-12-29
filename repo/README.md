# CyberSecurity-Screensavers

![Windows x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-1266AA) ![AI](https://img.shields.io/badge/AI-wsparcie-714BC1) ![Użytek osobisty](https://img.shields.io/badge/u%C5%BCytek-osobisty-007666)

Zacząłem od spadających zer i jedynek. Potem dodałem radar, mapę sieci i przykładowe zdarzenia z dzienników Windows. Tak powstało pięć wygaszaczy, które przygotowałem przy wsparciu AI.

Wszystkie alerty i wskaźniki są symulowane. Wygaszacze nie monitorują komputera ani sieci.

**[Pobierz wygaszacze z GitHub Releases](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases)** · [Instalacja](#instalacja)

## Galeria

GIF-y powstały z kodu animacji. W podglądach skróciłem czas między scenami. Czcionki i kolory mogą się nieco różnić w Windows.

### Nexus SOC 1.1

Co 25 sekund widok zmienia się z radaru na analizę incydentu, a następnie na schemat odtwarzania danych z kopii zapasowych.

![Nexus SOC 1.1 — podgląd animacji](previews/Nexus_SOC_v1_1.gif)

[Pobierz Nexus SOC 1.1 · ZIP](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/Nexus_SOC_v1_1_Windows_x64.zip)

### Sentinel X

Na mapie świata widać przepływ sygnałów. Po 30 sekundach pojawia się schemat infrastruktury z podziałem na Tier 0, 1 i 2.

![Sentinel X — podgląd animacji](previews/Sentinel_X.gif)

[Pobierz Sentinel X · ZIP](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/Sentinel_X_Windows_x64.zip)

### Sentinel DefenseGrid

Radar z tarczą, mapa zabezpieczeń i przykładowe zdarzenia Windows, w tym nieudane logowanie (4625) i blokada konta (4740).

![Sentinel DefenseGrid — podgląd animacji](previews/Sentinel_DefenseGrid.gif)

[Pobierz Sentinel DefenseGrid · ZIP](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/Sentinel_DefenseGrid_Windows_x64.zip)

### Sentinel SOC

Radar i graf połączeń pokazują, jak stacje robocze, kontroler domeny i serwer plików łączą się z systemem monitoringu.

![Sentinel SOC — podgląd animacji](previews/Sentinel_SOC.gif)

[Pobierz Sentinel SOC · ZIP](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/Sentinel_SOC_Windows_x64.zip)

### CyberSecurity Binary Rain

Zielone kolumny zer i jedynek spływają po czarnym tle w różnym tempie.

![CyberSecurity Binary Rain — podgląd animacji](previews/CyberSecurity_BinaryRain.gif)

[Pobierz CyberSecurity Binary Rain · ZIP](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/CyberSecurity_BinaryRain_Windows_x64.zip)

## Instalacja

1. W sekcji **Releases → Assets** wybierz ZIP z nazwą wygaszacza. Archiwum „Source code” zawiera tylko materiały z repozytorium.
2. Przed rozpakowaniem porównaj sumę SHA-256 pobranego ZIP-a z odpowiednim wpisem w pliku `SHA256SUMS.txt` z tego samego wydania. W PowerShell w folderze pobierania użyj np. `Get-FileHash .\Sentinel_X_Windows_x64.zip -Algorithm SHA256`.
3. Rozpakuj ZIP do stałego folderu. W środku znajdziesz też sumę pliku `.scr` w `SHA256.txt`.
4. Kliknij plik `.scr` prawym przyciskiem myszy i wybierz **Zainstaluj**. W Windows 11 opcja może być pod **Pokaż więcej opcji**.
5. Ustaw czas bezczynności i kliknij **Zastosuj**. Poruszenie myszą lub naciśnięcie klawisza kończy animację.

**Bezpieczeństwo** — pliki `.scr` są wykonywalne i nie mają podpisu cyfrowego. Zgodność sumy potwierdza zgodność pliku z wykazem. Jeśli suma się różni lub Windows blokuje uruchomienie, nie uruchamiaj pliku i nie wyłączaj zabezpieczeń.

## Prawa autorskie / Copyright

© 2026 Cezary Tworzewski – NetCyberSys.  
Wszelkie prawa zastrzeżone.

Wygaszacze ekranu są udostępniane bezpłatnie wyłącznie do użytku osobistego. Modyfikowanie, redystrybucja oraz wykorzystanie komercyjne wymagają uprzedniej pisemnej zgody autora.

---

© 2026 Cezary Tworzewski – NetCyberSys.  
All rights reserved.

The screensavers are provided free of charge for personal use only. Modification, redistribution and commercial use require prior written permission from the author.
