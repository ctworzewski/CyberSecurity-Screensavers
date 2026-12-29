# CyberSecurity-Screensavers

![Windows x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-1266AA) ![AI](https://img.shields.io/badge/AI-wsparcie-714BC1) ![Użytek osobisty](https://img.shields.io/badge/u%C5%BCytek-osobisty-007666)

Zacząłem od spadających zer i jedynek. Potem dodałem radar, mapę sieci i przykładowe zdarzenia z dzienników Windows. Tak powstało pięć wygaszaczy, które przygotowałem przy wsparciu AI.

Wszystkie alerty i wskaźniki są symulowane. Wygaszacze nie monitorują komputera ani sieci.

**[Pobierz wygaszacze z GitHub Releases](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases)** · [Sumy SHA-256](#sumy-kontrolne-sha-256) · [Instalacja](#instalacja)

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

## Sumy kontrolne SHA-256

Poniższe sumy dotyczą **archiwów ZIP z wydania v1.0.0**. Możesz też [pobrać wykaz SHA256SUMS.txt](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/SHA256SUMS.txt).

| Archiwum ZIP | SHA-256 |
|---|---|
| [Nexus_SOC_v1_1_Windows_x64.zip](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/Nexus_SOC_v1_1_Windows_x64.zip) | `53512e63ab609cd836687ffede7e26dd22f99e47f194000e0de69c191ab8661e` |
| [Sentinel_X_Windows_x64.zip](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/Sentinel_X_Windows_x64.zip) | `cc39faa384e94ff80a54d3b795532b2b841f098d8d3586b8779a70c5cb09c4c9` |
| [Sentinel_DefenseGrid_Windows_x64.zip](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/Sentinel_DefenseGrid_Windows_x64.zip) | `5bf91140d2a2359b5592248594f67c1a60ccfba7229ef38d7cb298c3863a0b70` |
| [Sentinel_SOC_Windows_x64.zip](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/Sentinel_SOC_Windows_x64.zip) | `15a1517c3cc1fbfff89df52cffeb38783fc978c2525537f834793e89bbc27cb3` |
| [CyberSecurity_BinaryRain_Windows_x64.zip](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/download/v1.0.0/CyberSecurity_BinaryRain_Windows_x64.zip) | `49721f6dbf350c94dc8121b20c071e5444e6f7085f9f950d96d51b9ff9fa9a48` |

### Jak sprawdzić pobrany plik w PowerShellu?

Otwórz PowerShell w folderze z pobranym archiwum. Dla Sentinel X wykonaj polecenie poniżej. Jeśli wybrałeś inny wygaszacz, wpisz nazwę jego pliku ZIP.

```powershell
(Get-FileHash -LiteralPath '.\Sentinel_X_Windows_x64.zip' -Algorithm SHA256).Hash
```

Porównaj wszystkie 64 znaki wyniku z odpowiednim wierszem tabeli. Wielkość liter nie ma znaczenia. Jeśli wartości się różnią, nie uruchamiaj wygaszacza. Sprawdź nazwę i wersję pliku, a następnie pobierz archiwum ponownie.

> [!WARNING]
> Pliki `.scr` to programy wykonywalne bez podpisu cyfrowego. Zgodność sumy pozwala sprawdzić integralność pliku, ale nie potwierdza jego bezpieczeństwa ani tożsamości autora. Jeśli Windows blokuje uruchomienie, pozostaw zabezpieczenia włączone.

## Instalacja

**Wymagania** — Windows 10 lub Windows 11 w wersji x64 (Intel lub AMD).

1. Pobierz ZIP pod wybraną animacją lub z sekcji **Assets** na [stronie wydania v1.0.0](https://github.com/ctworzewski/CyberSecurity-Screensavers/releases/tag/v1.0.0). Archiwa „Source code” zawierają materiały z repozytorium.
2. [Sprawdź sumę SHA-256](#sumy-kontrolne-sha-256) i rozpakuj archiwum do stałego folderu. W środku znajdziesz też `SHA256.txt` z osobną sumą dla pliku `.scr`.
3. Kliknij plik `.scr` prawym przyciskiem myszy i wybierz **Zainstaluj**. W Windows 11 ta opcja może znajdować się w menu **Pokaż więcej opcji**.
4. Ustaw czas bezczynności i kliknij **Zastosuj**. Aby zakończyć animację, porusz myszą lub naciśnij klawisz.

## Prawa autorskie / Copyright

© 2026 Cezary Tworzewski – NetCyberSys.  
Wszelkie prawa zastrzeżone.

Wygaszacze ekranu są udostępniane bezpłatnie wyłącznie do użytku osobistego. Modyfikowanie, redystrybucja oraz wykorzystanie komercyjne wymagają uprzedniej pisemnej zgody autora.

---

© 2026 Cezary Tworzewski – NetCyberSys.  
All rights reserved.

The screensavers are provided free of charge for personal use only. Modification, redistribution and commercial use require prior written permission from the author.
