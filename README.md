# World Currencies JSON

A lightweight JSON dataset of world currencies keyed by [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) codes.

## Data

The file [`currencies.json`](currencies.json) contains **110** currencies. Each entry includes:

| Field            | Description                         |
| ---------------- | ----------------------------------- |
| `code`           | ISO 4217 currency code (e.g. `USD`) |
| `name`           | English currency name               |
| `name_plural`    | Plural form of the name             |
| `symbol`         | Common display symbol               |
| `symbol_native`  | Native/local symbol                 |
| `decimal_digits` | Number of decimal places used       |
| `rounding`       | Rounding increment                  |

### Example

```json
{
  "USD": {
    "symbol": "$",
    "name": "US Dollar",
    "symbol_native": "$",
    "decimal_digits": 2,
    "rounding": 0,
    "code": "USD",
    "name_plural": "US dollars"
  }
}
```

## Download

Download the latest dataset without cloning the repo:

```bash
curl -fsSL -o currencies.json \
  https://raw.githubusercontent.com/fahidsarker/world-currencies-json/main/currencies.json
```

## Contributing

This dataset is meant to stay accurate and complete. **Feel free to fork this repo and open a pull request** if:

- a currency is **missing**
- any field is **wrong** (name, symbol, decimal digits, etc.)

Small, focused PRs are welcome.

## License

[MIT](LICENSE) — use, modify, and distribute freely.
