# CurrencyFreaks OpenAPI Specification

The official OpenAPI 3.0.3 specification for the [CurrencyFreaks](https://currencyfreaks.com) v2.0 REST API — live and historical exchange rates for 1000+ currencies, covering fiat, cryptocurrencies and precious metals. It also covers the keyless [Open Rates API](https://currencyfreaks.com/open-rates-api).

The spec lives in a single file: **[`openapi.yaml`](./openapi.yaml)**. An OpenAPI 3.1 version in JSON is at [currencyfreaks.com/openapi.json](https://currencyfreaks.com/openapi.json).

## Endpoints covered

| Endpoint | Description |
| --- | --- |
| `GET /supported-currencies` | Currency catalogue with metadata |
| `GET /currency-symbols` | Currency code → name map |
| `GET /historical-data-limits` | First and last available date per currency |
| `GET /rates/latest` | Current exchange rates |
| `GET /rates/historical` | Rates for a past date |
| `GET /timeseries` | Rates across a date range |
| `GET /ohlc` | Open, high, low and close rates for one day |
| `GET /average` | Average, minimum and maximum rates by month, quarter, year or range |
| `GET /fluctuation` | Change between two dates |
| `GET /convert/latest` | Convert an amount at current rates |
| `GET /convert/historical` | Convert an amount at a past date's rates |
| `GET /iptocurrency` | Convert an amount into the currency of an IP address |
| `GET https://open-rates.currencyfreaks.com/rates` | Daily reference rates, no API key |

Endpoint availability depends on your plan. The full plan matrix is in the `info.description` field of `openapi.yaml`, and on the [pricing page](https://currencyfreaks.com/pricing).

## Getting started

Try the Open Rates API first. It needs no signup and no key:

```bash
curl "https://open-rates.currencyfreaks.com/rates?base=USD"
```

For real-time rates, 1000+ currencies and the other endpoints, sign up for an API key at [currencyfreaks.com/signup](https://currencyfreaks.com/signup), then:

```bash
curl -H "X-apikey: YOUR_API_KEY" "https://api.currencyfreaks.com/v2.0/rates/latest?symbols=EUR,GBP"
```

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

Every endpoint needs an API key except the three metadata endpoints (`/supported-currencies`, `/currency-symbols`, `/historical-data-limits`) and the Open Rates API. Send the key in one of two ways:

- the `X-apikey` request header, which keeps the key out of URLs and server logs
- the `apikey` query parameter

The header name is `X-apikey`. A header named `apikey` is ignored, and the request fails with `400`.

Call the API from your backend and keep the key there. Never ship it in browser or mobile code.

## Notes for implementers

- **Numeric values are strings.** Every rate, amount and percentage from `api.currencyfreaks.com` is JSON-encoded as a string, not a number, to preserve full precision. Parse into a decimal type rather than a float. The Open Rates API returns plain JSON numbers.
- **Prefer JSON for crypto.** `format=xml` is supported, but XML element names are derived from currency codes and are normalised lossily for some cryptocurrency tickers. XML is fully reliable for fiat, metals, and any `symbols` list you control.
- **Plan gating returns `402`,** not `403`, when an endpoint is outside your plan.
- **`206` means some symbols were not found.** The body holds the rest. If none of the symbols exist, you get `404`.

## Validating changes

The spec is linted on every push and pull request. To check locally before committing:

```bash
npx @stoplight/spectral-cli lint openapi.yaml
npx @redocly/cli lint openapi.yaml
```

## SDKs and examples

- [Python SDK](https://github.com/CurrencyFreaks/cf-python-sdk)
- [Node.js and TypeScript SDK](https://github.com/CurrencyFreaks/cf-typescript-sdk)
- [Examples](https://github.com/CurrencyFreaks/currencyfreaks-examples) in Python, JavaScript, PHP, Java, C#, Go, Ruby on Rails, React, Vue, Svelte and more

## Feedback

If something here is inaccurate, out of date, or missing, please open an issue or a pull request — corrections are welcome.

For API questions, billing, or account support, contact us at [currencyfreaks.com/contact](https://currencyfreaks.com/contact).

## License

Released under the [MIT License](./LICENSE) — you are free to embed this specification in your own tooling, clients and documentation.