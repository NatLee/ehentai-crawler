[Back to the README](../README.md)

# How it works

```mermaid
flowchart LR
    site(["E-Hentai / ExHentai"])

    subgraph crawl["1 · crawl (fetch.py)"]
        direction TB
        limiter["wait for this host<br/>1–2 s by default"]
        transport["plain HTTP<br/>or Chrome via Selenium"]
        retry["retry 503s and timeouts<br/>after 5 s, 10 s, 20 s …"]
        limiter --> transport --> retry
    end

    subgraph parse["2 · parse (parse.py)"]
        direction TB
        listpage["list page<br/>→ galleries + Next link"]
        gallerypage["gallery page<br/>→ tags, favourites, rating,<br/>thumbnails"]
        imagepage["image page<br/>→ image URL + file name"]
    end

    subgraph download["3 · download (crawl.py)"]
        direction TB
        saved{"already<br/>saved?"}
        part["write .part,<br/>then rename"]
        skip["skip it<br/>(resume)"]
        saved -- no --> part
        saved -- yes --> skip
    end

    subgraph store["4 · store"]
        direction TB
        db[("list.db<br/>hentai_list<br/>page_information")]
        files[/"img/GALLERY_ID/FILE_NAME"/]
    end

    site <--> crawl
    crawl --> listpage & gallerypage & imagepage
    listpage -- "-c / -u" --> db
    db -- "galleries that are due<br/>-p / -to" --> gallerypage
    gallerypage --> db
    imagepage -- "-p / -cu" --> saved
    part --> files
```

The parser only reads HTML text and never touches the network, so the tests feed it small
hand-written pages. Worker threads fetch and parse; all database writes happen on the main
thread, one transaction per gallery or list page, so an interrupted run never leaves half a
row behind.

When the site pushes back, the crawler reacts like this:

| The site… | The crawler… |
|---|---|
| answers 503, 429 or another 5xx, or times out | waits 5 s, 10 s, 20 s … (at most 300 s) and tries again, up to `MAX_RETRIES` times |
| shows the "IP temporarily banned" page while you read the list | waits until the ban ends (the page says when; one hour if not) and carries on |
| shows that page while you crawl galleries | stops, keeps everything finished so far, and exits with status 255 |
| says a gallery was removed or not found | marks it `removed = 1` and stops visiting it |
| serves its 509 "quota exceeded" image | stops downloading; the remaining galleries get tags only |
| shows the "Content Warning" page | sends the `nw=1` cookie, and follows the "View Gallery" link if the page shows anyway |
| answers ExHentai requests with an empty page | stops and tells you to check the cookies |
