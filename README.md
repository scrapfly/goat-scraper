<p align="center">
  <a href="https://scrapfly.io/scrapers/goat"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="GOAT Scraper for Python. Sneaker listings and search." width="100%">
  </picture></a>
</p>

# GOAT Scraper for Python

Use a model name with `scrape_search` to find sneakers. Pass the product URLs to `scrape_products` to inspect specific releases.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-goat-com-fashion-apparel) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/goat-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [goat.py](goat.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_products` | `urls` | None |
| `scrape_search` | `query` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"query": "QUERY", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "status": {"type": "string"},
      "slug": {"type": "string"},
      "title": {"type": "string"},
      "pictureUrl": {"type": "string"},
      "inStock": {"type": "boolean"},
      "category": {"type": "string"},
      "productType": {"type": "string"},
      "brandName": {"type": "string"},
      "gender": {"type": "string"},
      "releaseDate": {
        "type": ["object", "null"],
        "properties": {"seconds": {"type": "integer"}, "nanos": {"type": "integer"}}
      },
      "localizedRetailPriceCents": {
        "type": ["object", "null"],
        "properties": {
          "amountCents": {"type": "integer"},
          "currency": {"type": "string"}
        }
      },
      "variantsList": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "productCondition": {"type": "integer"},
            "boxCondition": {"type": "integer"},
            "size": {
              "type": "object",
              "properties": {
                "gender": {"type": "integer"},
                "sizeUnit": {"type": "integer"},
                "size": {"type": "string"},
                "displayName": {"type": "string"}
              }
            },
            "localizedLowestPriceCents": {
              "type": "object",
              "properties": {
                "amountCents": {"type": "integer"},
                "currency": {"type": "string"}
              }
            }
          }
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_products</code> · brandName, color, designer, details</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "brandName": {"type": "string"},
      "color": {"type": "string"},
      "designer": {"type": "string"},
      "details": {"type": ["string", "null"]},
      "forAuction": {"type": ["boolean", "null"]},
      "id": {"type": "integer"},
      "internalShot": {"type": "string"},
      "maximumOfferCents": {"type": ["integer", "null"]},
      "midsole": {"type": ["string", "null"]},
      "minimumOfferCents": {"type": ["integer", "null"]},
      "name": {"type": "string"},
      "productCategory": {"type": "string"},
      "productType": {"type": "string"},
      "silhouette": {"type": "string"},
      "sizeBrand": {"type": "string"},
      "sizeRange": {"type": "array", "items": {"type": "number"}},
      "sku": {"type": "string"},
      "slug": {"type": "string"},
      "specialDisplayPriceCents": {"type": ["integer", "null"]},
      "specialType": {"type": "string"},
      "status": {"type": "string"},
      "upperMaterial": {"type": "string"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/goat-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
