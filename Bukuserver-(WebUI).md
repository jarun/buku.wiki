Buku includes a companion Web-application, Bukuserver (it requires additional dependencies; the package should be installed with `server` extra, i.e. `pip install buku[server]`).

Check out [Bukuserver README file](https://github.com/jarun/buku/tree/master/bukuserver#bukuserver) for more information.

<details><summary>Screenshots (from the same README file)</summary>

![home page](https://github.com/Buku-dev/buku-docs/blob/master/bukuserver/home-page.png?raw=true "home page")  
_home page_

![bookmarks page (with favicons enabled)](https://github.com/Buku-dev/docs/raw/master/bukuserver/bookmark-page-with-favicon-enabled.png "bookmarks page (with favicons enabled)")  
_bookmarks page (with favicons enabled)_

![bookmarks page with 'slate' theme and favicon enabled](https://github.com/Buku-dev/docs/blob/master/bukuserver/bookmark-page-with-slate-theme-and-favicon-enabled.png?raw=true "bookmarks page with 'slate' theme and favicon enabled")  
_bookmarks page with 'slate' theme and favicon enabled_

![stats page](https://github.com/Buku-dev/docs/raw/master/bukuserver/bookmark-stats.png "stats page")  
_stats page_

![tags page](https://github.com/Buku-dev/docs/blob/master/bukuserver/tag-page.png?raw=true "tags page")  
_tags page_
</details>

# Runner script

Since [configuring Bukuserver](https://github.com/jarun/buku/tree/master/bukuserver#configuration) requires setting up [environment variables](https://en.wikipedia.org/wiki/Environment_variable), and it has no builtin support for switching databases, a [runner script](https://github.com/jarun/buku/blob/master/bukuserver-runner/buku-server.py) was made. (It's quite convenient for managing multiple databases, both for normal use and during development.)

As explained in [the README file](https://github.com/jarun/buku/tree/master/bukuserver-runner#bukuserver-runner), you can install it in your [PATH](https://en.wikipedia.org/wiki/PATH_(variable)) to run from command line, or in a [shortcut](https://en.wikipedia.org/wiki/Shortcut_(computing)) to run from your desktop/applications menu; and settings (both for Bukuserver and the script itself) can be defined in `bukuserver.env` file within your buku settings folder (incidentally, DB files will be placed there as well):
```sh
# ~/.local/share/buku/bukuserver.env or %APPDATA%\Roaming\buku\bukuserver.env
BUKUSERVER='~/Sources/buku/'  # when running from sources (nightly/developer option)
BUKUSERVER_THEME=slate
BUKUSERVER_DISABLE_FAVICON=false
BUKUSERVER_OPEN_IN_NEW_TAB=true
```
Note that `BUKU_DEFAULT_DBDIR` can be used to specify an alternative DB directory.

## Screenshots

![DB selection dialog](https://github.com/user-attachments/assets/9bb3e1e3-73a6-49fb-b6b0-0cd38b894ab4 "DB selection dialog")  
_DB selection dialog – shown on startup (unless no DB files were found); initially the previous DB is selected_

![DB creation dialog](https://github.com/user-attachments/assets/5e7ce88d-cb54-4ec8-98e2-07d8b15ae89e "DB creation dialog")  
_DB creation dialog – shown if no DB was selected (or none found)_

![DB exists](https://github.com/user-attachments/assets/e4130f16-4501-4d90-b5e7-6cc823764fdb "DB exists")  
_A confirmation dialog is shown if new DB name is taken already_

![DB naming error](https://github.com/user-attachments/assets/7a38b660-529b-4ef5-bbcd-756531bb74fe "DB naming error")  
_DB name must be a valid filename, sans the `.db` extension (invalid chars: `/` on Linux, or any of `<>:"/\|?*` on Windows)_

![no-GUI mode](https://github.com/user-attachments/assets/6183b0c7-7ea4-445d-a90d-082aec72f67f "no-GUI mode")  
_DB selection prompt in console shell/no-GUI mode (`BUKU_NOGUI=y`)_
