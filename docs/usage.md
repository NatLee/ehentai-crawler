[Back to the README](../README.md)

# Usage and output

<p align="center">
  <img src="images/overnight-archive.webp" width="640"
       alt="A panda archivist watches progress bars on a laptop and files gallery cards under a warm desk lamp, with rain and moonlight outside.">
</p>

## Install

Python 3.10 or newer.

```sh
pip install "git+https://github.com/NatLee/ehentai-crawler"
```

That gives you the `ehentai-crawler` command. To load pages in a real Chrome instead of plain
HTTP (see `FETCHER` in the [settings](configuration.md#settings)), add the `browser` extra; Selenium then finds or downloads a matching
ChromeDriver by itself:

```sh
pip install "ehentai-crawler[browser] @ git+https://github.com/NatLee/ehentai-crawler"
```

From a clone, `pip install -e .` works too, and `python main.py …` is the same as
`ehentai-crawler …`.

## Example run

These commands ran against the bundled [fake site](development.md#try-it-offline), not the real one, so the
titles and tags are placeholders. In a terminal, `-c` and `-p` also draw a progress bar.

```console
$ ehentai-crawler -c
2026-11-03 23:14:30,569 - INFO : list done: 2 page(s) read, 5 added, 0 updated

$ ehentai-crawler -c
2026-11-03 23:14:30,850 - INFO : reached galleries already stored (newest: 2026-01-03 10:00); stopping
2026-11-03 23:14:30,851 - INFO : list done: 1 page(s) read, 0 added, 1 updated

$ ehentai-crawler -p
2026-11-03 23:14:31,111 - INFO : 5 galleries to visit with 24 workers
2026-11-03 23:14:31,133 - WARNING : gallery 1003 was removed or is unavailable; marking it removed
2026-11-03 23:14:31,207 - INFO : galleries done: 4 crawled (4 with every image), 1 removed, 0 failed

$ rm img/1005/page002.jpg
$ ehentai-crawler -cu http://127.0.0.1:8000/g/1005/0a1b2c3d4e/
2026-11-03 23:14:31,447 - INFO : gallery 1005: 1 of 3 images saved, 2 already there, 0 failed -> img/1005

$ ehentai-crawler -c --ex-mode
ehentai-crawler: error: https://exhentai.org/ needs the ExHentai login cookies. Set EHENTAI_IPB_MEMBER_ID and EHENTAI_IPB_PASS_HASH (or [ExHentaiAccess] in setting.ini), or use E-Hentai with --no-ex-mode.
```

## What you get

Images keep the file names the site shows, without spaces:

```text
img
├── 1001
│   └── single.png
├── 1002
│   └── single.png
├── 1004
│   └── single.png
└── 1005
    ├── page001.jpg
    ├── page002.jpg
    └── page003.jpg
```

`list.db` is a SQLite file with two tables. Open it with
[DB Browser for SQLite](https://sqlitebrowser.org/) or the `sqlite3` command.

- `hentai_list`: one row per gallery from the list: `gallery_id`, `url_hash` (the token in the
  gallery URL), `big_tag` (category), `title`, `timestamp` (posted, as the list shows it),
  `uploader`, `pages`, and `removed` (1 once the site says it is gone).
- `page_information`: one row per visited gallery: `tags` as JSON (`{"namespace": ["tag", …]}`),
  `favorited_time`, `rating_count`, `average_score`, `last_update_time` (when it was crawled,
  one hour early as a safety margin), and `all_downloaded_check` (1 when every image is saved).

```console
$ sqlite3 -header -column list.db "SELECT gallery_id, big_tag, title, timestamp, uploader, pages, removed FROM hentai_list"
gallery_id  big_tag    title                 timestamp         uploader    pages  removed
----------  ---------  --------------------  ----------------  ----------  -----  -------
1005        Misc       Sample Gallery One    2026-01-03 10:00  uploader-a  3      0
1004        Image Set  Sample Gallery Two    2026-01-02 09:30  uploader-b  1      0
1003        Misc       Sample Gallery Three  2026-01-01 08:00  (Disowned)  2      1
1002        Misc       Sample Gallery Four   2025-12-31 23:59  uploader-a  1      0
1001        Image Set  Sample Gallery Five   2025-12-30 12:00  uploader-c  1      0

$ sqlite3 -header -column list.db "SELECT gallery_id, json_extract(tags, '$.sample') AS sample_tags, favorited_time, rating_count, average_score FROM page_information WHERE gallery_id = 1005"
gallery_id  sample_tags           favorited_time  rating_count  average_score
----------  --------------------  --------------  ------------  -------------
1005        ["alpha","beta two"]  1012            7             4.25
```

Crawling on two machines? Give each its own database, then merge one into the other. Rows are
matched by gallery ID, the newer row wins, and a "removed" mark from either side is kept:

```sh
ehentai-crawler -ds /path/to/other/list.db
```
