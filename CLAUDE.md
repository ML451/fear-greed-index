# CLAUDE.md — fear-greed-index

A small Python package that scrapes CNN's Fear & Greed Index and exposes it as objects,
charts and a printable report. Fork of `DidierRLopes/fear-greed-index` (MIT), originally
built to feed the economy menu of GamestonkTerminal. Poetry-managed, published to PyPI.

```
fear_greed_index/
├── scrape_cnn.py            HTTP + BeautifulSoup helpers, rotating User-Agent
├── CNNFearAndGreedIndex.py  the public class — 7 indicators, summary, charts
└── FearAndGreedIndicator.py one indicator: rating, description, last-changed note
feargreed_index.ipynb        usage demo
docs/                        Sphinx
```

Public API is re-exported from `fear_greed_index/__init__.py`: `CNNFearAndGreedIndex` and
`FearAndGreedIndicator`. Keep that surface stable — it is what downstream callers import.

## Read this before debugging anything

**The upstream page this package scrapes no longer exists.** `scrape_cnn.py` requests
`https://money.cnn.com/data/fear-and-greed/`, and CNN retired money.cnn.com's markets
section: that URL now returns HTTP 200 after redirecting to
`https://www.cnn.com/markets/fear-and-greed` — a different, JavaScript-rendered page with
entirely different markup.

That combination is the worst possible failure shape, and it is why this warning is first:

- `requests` follows the redirect, so **there is no exception and no non-200 status.**
- `BeautifulSoup` parses the new page fine — it just contains none of the old selectors.
- The result is empty or `None` indicators, which surface as missing attributes or a blank
  report much further downstream than the actual cause.

`_get_chart` is dead the same way: it hits
`http://markets.money.cnn.com/Marketsdata/Api/Chart/FearGreedHistoricalImage`, on a host that
no longer serves that API (and over plain HTTP).

**So: do not start by assuming the caller's code is wrong.** A bug report of "returns
nothing" is almost certainly this. Reviving the package means re-pointing it at the current
source — the new page loads its data from a JSON endpoint rather than embedding it in HTML,
which would replace the scrape-and-parse design with a request-and-deserialize one. That is a
rewrite of `scrape_cnn.py`, not a selector tweak, and it is a decision worth making
deliberately.

## Conventions

- **Numpy-style docstrings**, declared per-module with `__docformat__ = "numpy"`, and Sphinx
  builds from them. Every public function documents Parameters and Returns — match it,
  including on private helpers, which the existing code does.
- Leading-underscore helpers in `scrape_cnn.py` are private; the class layer is the API.
- **Dependencies stay minimal**: `requests`, `bs4`, `lxml`, `matplotlib`, `Pillow`. The
  parser is explicitly `"lxml"`, not the stdlib default — changing it changes parse behaviour
  on malformed markup.
- `python = ">=3.7"` is declared with no upper bound. That is very old; if you modernise it,
  do it as its own change and say what it drops.

## Releasing

`.github/workflows/main.yml` is the only workflow. It triggers **on pushing a tag matching
`*.*.*`** and publishes straight to PyPI via `JRubics/poetry-publish@v1.6` using the
`PYPI_TOKEN` secret.

There is no test job, no lint job and no gate of any kind — **a tag push is a release.**
Bump `version` in `pyproject.toml` and tag only when you actually mean to publish. Note the
package name and author in `pyproject.toml` are still upstream's; publishing from this fork
under that name is not yours to do.

## Sharp edges

- **`_get_user_agent()` rotates through a hardcoded list of browser User-Agent strings** —
  all Firefox 82–86, i.e. from around 2021, now conspicuously old. It exists to look like a
  browser to CNN. Keep any use of this package to personal, low-volume requests; don't build
  something that hammers the endpoint.
- `_get_chart` uses `http://`, not HTTPS.
- `r.raw.decode_content = True` is set after `r.content` has already been read — it does
  nothing there. Harmless, but don't copy the pattern.
- `index_chat` (sic) is the documented attribute name for the chart, typo and all. It is part
  of the public surface; renaming it is a breaking change.

## This is a fork

Upstream is `DidierRLopes/fear-greed-index`. It appears unmaintained relative to CNN's
migration. Fixes here are genuinely local — but check upstream first in case the rewrite has
already happened somewhere.
