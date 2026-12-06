# go-jlcpcb-parts

[![Go Reference](https://pkg.go.dev/badge/github.com/PatrickWalther/go-jlcpcb-parts.svg)](https://pkg.go.dev/github.com/PatrickWalther/go-jlcpcb-parts)
[![Go Report Card](https://goreportcard.com/badge/github.com/PatrickWalther/go-jlcpcb-parts)](https://goreportcard.com/report/github.com/PatrickWalther/go-jlcpcb-parts)
[![Tests](https://github.com/PatrickWalther/go-jlcpcb-parts/actions/workflows/test.yml/badge.svg)](https://github.com/PatrickWalther/go-jlcpcb-parts/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Zero-dependency Go client for the public [JLCPCB Parts](https://jlcpcb.com/parts) web endpoints (Go 1.23+): search, parametric facets, part details, PCBA attrition/order calculators, categories, and file downloads.

> **Note:** JLCPCB does not provide an official public parts API; endpoints are undocumented and may change without notice.

## Installation

```bash
go get github.com/PatrickWalther/go-jlcpcb-parts
```

## Quick Start

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/PatrickWalther/go-jlcpcb-parts"
)

func main() {
	client := jlcpcb.NewClient()
	ctx := context.Background()

	// Keyword or parametric search
	resp, err := client.Search.Keyword(ctx, &jlcpcb.SearchRequest{
		Keyword:          "100nF 0402",
		PageSize:         10,
		ComponentType:    jlcpcb.ComponentTypeBase,
		IncludePreferred: true,
		StockOnly:        true,
	})
	if err != nil {
		log.Fatal(err)
	}
	for _, p := range resp.Products {
		fmt.Printf("%s (%s) | %s | stock=%d\n", p.ComponentCode, p.LibraryType(), p.ComponentModelEn, p.StockCount)
	}

	// Exact part detail by JLC code
	detail, err := client.Product.Detail(ctx, "C2040")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%s: %s, MSL=%s\n", detail.ComponentCode, detail.AssemblyProcess, detail.MoistureSensitivityLevelEn)
}
```

## Services & Key Methods

| Service | Methods |
|---|---|
| `client.Search` | `Keyword(ctx, req)`, `Query(ctx, req)` (optional keyword, category/attribute/PCBA filters), `Pages(ctx, req, fn)`, `Facets(ctx, req)` |
| `client.Product` | `Details(ctx, codeOrMPN)`, `Detail(ctx, jlcCode)`, `DetailsByIDs(ctx, ids)` (batched, up to 250 IDs/req; includes `BuyPrices` and stable file access IDs) |
| `client.Assembly` | `Attrition(ctx, rows)`, `OrderQuantities(ctx, rows)` (plus local `EstimateAttrition` / `EstimateOrderQty`) |
| `client.Category` | `Info(ctx, id)` (resolve numeric category ID to parent/leaf names) |
| `client.File` | `Open(ctx, accessID)` (download image or datasheet PDF; detects `ContentType` from body bytes) |

Useful helpers on `Product` / `ComponentDetail` / `ParamFacet`:
- `LibraryType()` (`basic`, `preferred`, `extended`), `Buyable()`, `Category()`, `PartsOrderQuote(qty)`, `LeadTimeDays()`
- `SortedComponentPrices()`, `SortedBuyComponentPrices()`, `SortPriceBreaks(breaks)`
- `StableImageURL()`, `StableThumbnailURL()`, `StableDatasheetURL()`, `DatasheetURLs()`, `FileURL(accessID)`, `IsSignedURL(url)`
- `ParamFacet.Canonical(input)` — normalizes strings like `"0.1uF"` to the exact facet string (e.g. `"100nF"`) required by JLCPCB's server-side attribute filters.

## Options & Defaults

Pass options to `jlcpcb.NewClient(opts...)`:

- `WithHTTPClient(*http.Client)` — set a longer/zero timeout for large `File.Open` downloads (default 30s).
- `WithAPIRoot(url)`, `WithBaseURL(url)` — custom endpoints for testing.
- `WithRateLimit(rps)` — token bucket rate limit (default 5 req/s).
- `WithRetryConfig(RetryConfig)` — default 3 retries, 100ms–10s exponential backoff on network/429/5xx.
- `WithCache(Cache)`, `WithCacheConfig(CacheConfig)`, `WithoutCache()` — in-memory caching enabled by default (Search/Details 5m, Facets 15m, Category 24h; calculators and files are not cached). Call `client.ClearCache()` to flush.

## Errors & Caveats

- Sentinel errors (`errors.Is`): `ErrInvalidRequest`, `ErrNotFound`, `ErrRateLimited`, `ErrServer`, `ErrRejected` (envelope code 101). Full details are in `*jlcpcb.APIError`.
- Signed image/datasheet URLs expire in 30–60 minutes; prefer `FileURL(accessID)` (available from `DetailsByIDs`) or download immediately.
- Attribute filters match exact facet strings; use `client.Search.Facets` + `ParamFacet.Canonical` to resolve values.

## Testing

```bash
go test ./...
go test -tags=integration -run Integration ./...
```

## License

MIT — see [LICENSE](LICENSE).
