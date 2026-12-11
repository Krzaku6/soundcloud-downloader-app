# SoundCloud Downloader

Download SoundCloud playlists (and single tracks) to **MP3** or **M4A**. Keeps the title, artist, cover art, album (playlist name), track number, genre and year.

## Download

👉 **[SoundCloudDownloader.exe](https://github.com/Krzaku6/soundcloud-downloader-app/releases/latest/download/SoundCloudDownloader.exe)** (Windows, about 19 MB)

## How to run

1. Double-click the downloaded file. No need to install Python or anything else.
2. If Windows shows “Windows protected your PC”, click **More info → Run anyway** (the program has no paid code-signing certificate).
3. Paste a playlist link (or several, one per line), choose **MP3** or **M4A** and click **Download**.
4. On the first download the program fetches ffmpeg by itself (about 90 MB, one time only).

Files are saved to `Music\SoundCloud\<playlist name>` and named `Artist - Title`. Downloading the same playlist again only fetches new tracks.

SoundCloud only offers 30-second previews of Go+ and region-blocked tracks, so the program skips them.
