# SubCinema

SubCinema is a lightweight Windows desktop app for finding Romanian and English subtitles. Drop a movie into the window, compare releases from your configured providers and save your selection beside the video.

## Get started on Windows

1. Download this repository using **Code → Download ZIP**, then extract it into a writable folder.
2. Double-click `Start.bat`. On the first run it calls `Build.bat`, which looks for Python 3.10–3.14 with Tkinter. If needed, it attempts to install Python 3.12 through WinGet. The build downloads dependencies, runs the tests and packages the app with PyInstaller.
3. Open **Sources and API keys**, enter at least one key, click **Test all API keys**, then **Save**.
4. Drag a movie into the main window. Check the detected title and year, choose your languages and use **Search** if you change the filters.
5. Select a release and click **Download selected**.

After building, start `dist/SubCinema.exe` directly. Keep the adjacent `_internal` folder. To update a previous build, close the app and run `Build.bat` again.

## Connect a provider

| Provider | Get a key | Optional environment variable |
| --- | --- | --- |
| OpenSubtitles | [API consumers](https://www.opensubtitles.com/en/consumers) | `OPENSUBTITLES_API_KEY` |
| SubDL | [API documentation](https://subdl.com/api-doc) | `SUBDL_API_KEY` |
| Subs.ro | [API access](https://subs.ro/api) | `SUBS_RO_API_KEY` |
| SubSource | [API dashboard](https://subsource.net/dashboard/api) | `SUBSOURCE_API_KEY` |

The key check sends one search request per configured built-in provider. Search access and download quotas can differ. On Windows, saved keys use DPAPI and live in `SubCinema.keys` beside the executable or source script. To move keys between folders, copy that file on the same computer under the same Windows account. Keep it private.

## Choose a release

Romanian results appear first. Within each language, the app prioritizes file fingerprint matches and compares edition clues such as BluRay, WEB-DL, Extended and release-group names. Click **Downloads** or **Rating** to sort by available statistics. A dash means the provider supplied no usable value.

For `Arrival.2016.BluRay.mkv`, the default naming option produces `Arrival.2016.BluRay.ro.srt` or `Arrival.2016.BluRay.en.srt`. Clear **Add language to filename** for `Arrival.2016.BluRay.srt`. Existing files prompt for confirmation. Supported subtitle formats include SRT, VTT, ASS and SSA. For ZIP archives with multiple compatible files, choose the entry you want.

## Development

See the [contribution guide](CONTRIBUTING.md) to run the app from source, test changes and submit a pull request. The [provider guide](ADDING_SOURCES.md) walks through adding a subtitle service at build time.
