# CurrencyFreaks OpenAPI Specification

The official OpenAPI 3.0.3 specification for the [CurrencyFreaks](https://currencyfreaks.com) v2.0 REST API — live and historical exchange rates for around 1,026 currencies, covering fiat, cryptocurrencies and precious metals.

The spec lives in a single file: **[`openapi.yaml`](./openapi.yaml)**.

## Endpoints covered

| Endpoint | Description |
| --- | --- |
| `GET /supported-currencies` | Currency catalogue with metadata |
| `GET /currency-symbols` | Currency code → symbol map |
| `GET /historical-data-limits` | Earliest available date per currency |
| `GET /rates/latest` | Current exchange rates |
| `GET /rates/historical` | Rates for a past date |
| `GET /timeseries` | Rates across a date range |
| `GET /fluctuation` | Change between two dates |
| `GET /convert/latest` | Convert an amount at current rates |
| `GET /convert/historical` | Convert an amount at a past date's rates |
| `GET /iptocurrency` | Resolve a currency from an IP address |

Endpoint availability depends on your subscription tier. The full plan matrix is in the `info.description` field of `openapi.yaml`, and on the [pricing page](https://currencyfreaks.com/pricing).

## Getting started

Sign up for a free API key at [currencyfreaks.com/signup](https://currencyfreaks.com/signup) — no card required.

View the docs interactively:

```bash
npx @redocly/cli preview-docs openapi.yaml
```

Generate a client (example: TypeScript):

```bash
npx @openapitools/openapi-generator-cli generate \
  -i openapi.yaml -g typescript-fetch -o ./client
```

`openapi-generator` supports 50+ targets, including Python, Go, Java, C#, PHP and Rust. You can also paste the file into [editor.swagger.io](https://editor.swagger.io) or import it directly into Postman or Insomnia.

## Authentication

Every endpoint except the three metadata endpoints requires an `apikey` **query parameter**. There is no header-based alternative — sending `apikey` as an HTTP header returns `400`.

Because the key travels in the query string, call the API from your backend rather than from browser JavaScript. Proxy through your own endpoint and keep the key server-side; CORS headers are deliberately not returned.

## Notes for implementers

- **All numeric values are strings.** Every rate, amount and percentage is JSON-encoded as a string, not a number, to preserve full precision. Parse into a decimal type rather than a float.
- **Prefer JSON for crypto.** `format=xml` is supported, but XML element names are derived from currency codes and are normalised lossily for some cryptocurrency tickers. XML is fully reliable for fiat, metals, and any `symbols` list you control.
- **Plan gating returns `402`,** not `403`, when an endpoint is outside your subscription tier.

## Validating changes

The spec is linted on every push and pull request. To check locally before committing:

```bash
npx @stoplight/spectral-cli lint openapi.yaml
npx @redocly/cli lint openapi.yaml
```

## Feedback

If something here is inaccurate, out of date, or missing, please open an issue or a pull request — corrections are welcome.

For API questions, billing, or account support, contact us at [currencyfreaks.com/contact](https://currencyfreaks.com/contact).

## License

Released under the [MIT License](./LICENSE) — you are free to embed this specification in your own tooling, clients and documentation.