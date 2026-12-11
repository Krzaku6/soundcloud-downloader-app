# SoundCloud Downloader

Program do pobierania playlist (i pojedynczych utworów) z SoundCloud do **MP3** albo **M4A**. Zapisuje tytuł, wykonawcę, okładkę, album (nazwa playlisty), numer utworu, gatunek i rok.

## Pobierz

👉 **[SoundCloudDownloader.exe](https://github.com/Krzaku6/soundcloud-downloader-app/releases/latest/download/SoundCloudDownloader.exe)** (Windows, ok. 18 MB)

## Jak uruchomić

1. Uruchom pobrany plik dwuklikiem. Nie trzeba instalować Pythona ani niczego innego.
2. Jeśli Windows pokaże „System Windows ochronił ten komputer”, kliknij **Więcej informacji → Uruchom mimo to** (program nie ma płatnego podpisu cyfrowego).
3. Wklej link do playlisty (albo kilka, każdy w osobnej linii), wybierz **MP3** lub **M4A** i kliknij **Pobierz**.
4. Przy pierwszym pobieraniu program sam ściągnie ffmpeg (ok. 90 MB, jednorazowo).

Pliki trafiają do `Muzyka\SoundCloud\<nazwa playlisty>` i nazywają się `Wykonawca - Tytuł`. Ponowne pobranie tej samej playlisty ściąga tylko nowe utwory.

Utwory Go+ i zablokowane w danym kraju SoundCloud udostępnia tylko jako 30-sekundowe podglądy, więc program je pomija.
