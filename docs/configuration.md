[Back to the README](../README.md)

# Options and settings

## Options

The six options of the original version keep their names, short forms and meaning. They take an
optional yes/no (`-c` and `-c yes` crawl, `-c no` doesn't). When you give several, they run in
the order below.

| Option | What it does |
|---|---|
| `-c`, `--crawl_list` | Crawl the gallery list from the front page; stop at galleries already stored. |
| `-u`, `--update_crawl_list` | Crawl the whole list again and refresh every stored row. |
| `-p`, `--crawl_each_page` | Visit every gallery that is due: tags, favourites, rating and images. |
| `-to`, `--crawl_tag_only` | The same without images. |
| `-cu`, `--crawl_with_url URL` | Download one gallery by URL into the image folder (not stored in the database). |
| `-ds`, `--database_sync PATH` | Merge a database crawled on another machine into this one. |

<details>
<summary>Full <code>ehentai-crawler --help</code></summary>

```text
usage: ehentai-crawler [-h] [--version] [-c [BOOL]] [-u [BOOL]] [-p [BOOL]] [-to [BOOL]]
                       [-cu GALLERY_URL] [-ds OTHER_DATABASE_PATH] [--config PATH]
                       [--ex-mode | --no-ex-mode] [--fetcher {http,browser}]
                       [--headless | --no-headless] [--number-of-thread NUMBER_OF_THREAD]
                       [--request-delay REQUEST_DELAY] [--max-retries MAX_RETRIES]
                       [--timeout TIMEOUT] [--image-folder-path IMAGE_FOLDER_PATH]
                       [--database-path DATABASE_PATH] [--log-level {DEBUG,INFO,WARNING,ERROR}]

EHentai Crawler: build the gallery list first (-c), then crawl tags only (-to) or tags and images
(-p) for every gallery in it. -cu downloads one gallery by URL, -ds merges a database crawled on
another machine. Run with no options to see this help.

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit

what to crawl (run in this order when several are given):
  -c [BOOL], --crawl_list [BOOL]
                        Crawl the gallery list from the front page; stop at galleries already
                        stored.
  -u [BOOL], --update_crawl_list [BOOL]
                        Crawl the whole gallery list again and refresh every stored row.
  -p [BOOL], --crawl_each_page [BOOL]
                        Crawl tags and download images of every stored gallery that needs it.
  -to [BOOL], --crawl_tag_only [BOOL]
                        Like -p, but only tags, favourites and ratings; no images.
  -cu GALLERY_URL, --crawl_with_url GALLERY_URL
                        Download one gallery by URL into the image folder (not stored in the
                        database).
  -ds OTHER_DATABASE_PATH, --database_sync OTHER_DATABASE_PATH
                        Merge another crawler's database into this one.

settings:
  --config PATH         settings file [EHENTAI_CONFIG, default: ./setting.ini]
  --ex-mode, --no-ex-mode
                        Crawl ExHentai instead of E-Hentai (needs the two login cookies).
                        [EHENTAI_EX_MODE, default: True]
  --fetcher {http,browser}
                        How pages are loaded: 'http' (plain requests) or 'browser' (Chrome through
                        Selenium, needs pip install 'ehentai-crawler[browser]'). [EHENTAI_FETCHER,
                        default: http]
  --headless, --no-headless
                        Hide the Chrome window (browser fetcher only). [EHENTAI_HEADLESS, default:
                        False]
  --number-of-thread NUMBER_OF_THREAD
                        Galleries crawled at the same time. [EHENTAI_NUMBER_OF_THREAD, default:
                        24]
  --request-delay REQUEST_DELAY
                        Minimum seconds between two requests to the same host; a random extra of
                        up to the same amount is added. [EHENTAI_REQUEST_DELAY, default: 1.0]
  --max-retries MAX_RETRIES
                        Retries for timeouts and server errors, with exponential backoff.
                        [EHENTAI_MAX_RETRIES, default: 5]
  --timeout TIMEOUT     Seconds to wait for one response. [EHENTAI_TIMEOUT, default: 60.0]
  --image-folder-path IMAGE_FOLDER_PATH
                        Images go to <folder>/<gallery id>/<file name>.
                        [EHENTAI_IMAGE_FOLDER_PATH, default: img]
  --database-path DATABASE_PATH
                        SQLite file with the gallery list and metadata. [EHENTAI_DATABASE_PATH,
                        default: list.db]
  --log-level {DEBUG,INFO,WARNING,ERROR}
                        How chatty the log is. [EHENTAI_LOG_LEVEL, default: INFO]

Settings are read from, later wins: built-in defaults, setting.ini (or --config / EHENTAI_CONFIG),
environment variables EHENTAI_<KEY>, then the flags above. The ExHentai cookies are only read from
the settings file or from EHENTAI_IPB_MEMBER_ID and EHENTAI_IPB_PASS_HASH, never from flags. Be
gentle with the site: the defaults wait 1-2 s between requests to it.
```

</details>

Exit status: 0 when done, 1 when the site kept failing or its pages no longer look as expected,
2 for bad input (options, settings, a URL that isn't a gallery), 130 after Ctrl+C, and 255 when
the site bans the IP during a gallery crawl.

## Settings

Every setting has one name and three ways to set it. Later ones win:

1. the default in the table,
2. `setting.ini` in the current folder (or the file given by `--config` / `EHENTAI_CONFIG`);
   start from [`setting.example.ini`](../setting.example.ini),
3. an environment variable `EHENTAI_<KEY>`,
4. a command-line flag. The cookies and URLs have no flag, so they stay out of your shell history.

| Key (section) | Default | Environment variable | Flag | What it does |
|---|---|---|---|---|
| `EX_MODE` (Mode) | `True` | `EHENTAI_EX_MODE` | `--ex-mode` / `--no-ex-mode` | Crawl ExHentai instead of E-Hentai (needs the two login cookies). |
| `FETCHER` (Mode) | `http` | `EHENTAI_FETCHER` | `--fetcher` | `http` (plain requests) or `browser` (Chrome through Selenium; needs the `browser` extra). |
| `HEADLESS` (Mode) | `False` | `EHENTAI_HEADLESS` | `--headless` / `--no-headless` | Hide the Chrome window (browser fetcher only). |
| `EHENTAI_INDEX` (HentaiUrl) | `https://e-hentai.org/` | `EHENTAI_EHENTAI_INDEX` | — | E-Hentai front page. |
| `EHENTAI_GALLERY` (HentaiUrl) | `https://e-hentai.org/g/` | `EHENTAI_EHENTAI_GALLERY` | — | E-Hentai gallery URL prefix. |
| `EXHENTAI_INDEX` (HentaiUrl) | `https://exhentai.org/` | `EHENTAI_EXHENTAI_INDEX` | — | ExHentai front page. |
| `EXHENTAI_GALLERY` (HentaiUrl) | `https://exhentai.org/g/` | `EHENTAI_EXHENTAI_GALLERY` | — | ExHentai gallery URL prefix. |
| `IPB_MEMBER_ID` (ExHentaiAccess) | empty | `EHENTAI_IPB_MEMBER_ID` | — | ExHentai login cookie `ipb_member_id`. Only ever sent to ExHentai. |
| `IPB_PASS_HASH` (ExHentaiAccess) | empty | `EHENTAI_IPB_PASS_HASH` | — | ExHentai login cookie `ipb_pass_hash`. Only ever sent to ExHentai. |
| `NUMBER_OF_THREAD` (Parallel) | `24` | `EHENTAI_NUMBER_OF_THREAD` | `--number-of-thread` | Galleries crawled at the same time. `REQUEST_DELAY` still sets the pace per host. |
| `REQUEST_DELAY` (Politeness) | `1.0` | `EHENTAI_REQUEST_DELAY` | `--request-delay` | Minimum seconds between two requests to the same host, plus a random extra of up to the same amount. |
| `MAX_RETRIES` (Politeness) | `5` | `EHENTAI_MAX_RETRIES` | `--max-retries` | Retries for timeouts and server errors, with exponential backoff. |
| `TIMEOUT` (Politeness) | `60.0` | `EHENTAI_TIMEOUT` | `--timeout` | Seconds to wait for one response. |
| `USER_AGENT` (Politeness) | `ehentai-crawler/VERSION (+repo URL)` | `EHENTAI_USER_AGENT` | — | User-Agent of plain HTTP requests (the browser keeps Chrome's own). |
| `IMAGE_FOLDER_PATH` (ImageFolder) | `img` | `EHENTAI_IMAGE_FOLDER_PATH` | `--image-folder-path` | Images go to `<folder>/<gallery id>/<file name>`. |
| `DATABASE_PATH` (Database) | `list.db` | `EHENTAI_DATABASE_PATH` | `--database-path` | SQLite file with the gallery list and metadata. |
| `LOG_LEVEL` (Logging) | `INFO` | `EHENTAI_LOG_LEVEL` | `--log-level` | `DEBUG`, `INFO`, `WARNING` or `ERROR`. |

Keep real cookies out of git: `setting.ini` is in `.gitignore`, and the crawler never logs them.
