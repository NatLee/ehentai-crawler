[Back to the README](../README.md)

# Development

## Try it offline

The tests come with a tiny fake site (`tests/fake_site.py`) that serves hand-written pages with
placeholder text and a few bytes of text as "images". It is handy for trying options without
bothering the real site. From a clone:

```sh
pip install -e .
python -m tests.fake_site 8000 &        # fake site at http://127.0.0.1:8000/

export EHENTAI_EX_MODE=false
export EHENTAI_EHENTAI_INDEX=http://127.0.0.1:8000/
export EHENTAI_EHENTAI_GALLERY=http://127.0.0.1:8000/g/
export EHENTAI_REQUEST_DELAY=0          # fine for your own fake site, never for the real one

ehentai-crawler -c && ehentai-crawler -p
```

Every example in [usage and output](usage.md) was produced this way.

## Development

```sh
pip install -e ".[dev]"
python -m pytest            # 130+ tests, all offline against the fake site
ruff check . && ruff format --check .
mypy                        # strict
```

The code lives in `ehentai_crawler/`: `settings.py` (one table of settings for the INI file,
environment and flags), `fetch.py` (pace, retries, HTTP and Chrome), `parse.py` (HTML in,
dataclasses out), `crawl.py` (the pipeline), `db.py` (SQLite) and `cli.py`.

Found a page the parser no longer understands? Open an issue with the error message. Please
don't attach the page itself.

## Upgrading from the 2019 version

Your `list.db` and image folders work as they are: the tables and the folder layout did not
change. What did:

- **No more bundled ChromeDriver.** Pages load over plain HTTP by default, which is what the old
  Chrome setup amounted to (it had JavaScript and images switched off). For Chrome, install the
  `browser` extra and set `FETCHER = browser`; Selenium fetches a matching driver. This also
  fixes the old start-up crash with current Selenium (`executable_path` was removed in 4.10).
- **Settings.** `setting.ini` is now yours and ignored by git; the template is
  `setting.example.ini`. An old `setting.ini` still works: the `<YOUR_…>` placeholders count as
  "no cookie", and `EHENTAI_LIST` / `EXHENTAI_LIST` are ignored because the site now pages with
  "Next" links instead of `?page=N`.
- **Fixes.** `-cu` works (it passed the gallery token where a URL belonged and retried forever),
  `-c False` now means "don't", removed galleries are no longer crawled again on every run, a
  merge keeps the other side's "removed" mark, and merge errors no longer drop into a debugger.
- **New.** Resume (saved images are skipped, downloads go through `.part` files), a pace limit
  per host, retries with backoff, ban waits that follow what the site says, and settings from
  environment variables and flags.
- **Tags** are written as JSON. Old rows hold the same structure as a Python literal;
  `ast.literal_eval` reads both, and `json_extract` works on new rows.
