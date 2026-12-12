# humanize-emela

Numbers, sizes and times for people to read, for [Emela](https://emela.dev). A port of [dustin/go-humanize](https://github.com/dustin/go-humanize).

- `bytes`, `ibytes`, `parse_bytes`, `comma` and `rel_time` give the same output as go-humanize (its test cases are ported)
- Pure functions; only `time` reads the `Clock` effect
- Works on every target: `js`, `native` and `wasm`

## Install

```toml
[dependencies]
"github.com/Allianaab2m/humanize-emela" = "v0.1.0" # x-release-please-version
```

The root module is `Humanize`.

## Usage

```emela
import Humanize
import Std.Console.{Console, SystemConsole}
import Std.Duration.{Duration}
import Std.Instant.{Instant}

fn main() {
  with SystemConsole {
    console <- Console
    console.print_line(Humanize.bytes(82854982))                  # "83 MB"
    console.print_line(Humanize.ibytes(82854982))                 # "79 MiB"
    console.print_line(Int64.to_string(Humanize.parse_bytes("42 MiB"))) # "44040192"
    console.print_line(Humanize.comma(1234567))                   # "1,234,567"
    console.print_line(Humanize.ordinal(22))                      # "22nd"

    now = Instant.from_unix_milliseconds(1765540800000)
    then = Instant.subtract(now, Duration.minutes(3))
    console.print_line(Humanize.rel_time(then, now))              # "3 minutes ago"
    console.print_line(Humanize.duration(Duration.seconds(5400))) # "1h 30m"
  }
}
```

## API

| Declaration | Signature | Description |
|---|---|---|
| `bytes` | `(n: Int64) -> String` | SI units, powers of 1000: `"0 B"`, `"1.5 kB"`, `"83 MB"` |
| `ibytes` | `(n: Int64) -> String` | IEC units, powers of 1024: `"1023 B"`, `"1.0 KiB"`, `"79 MiB"` |
| `parse_bytes` | `(s: String) -> Int64 fails InvalidBytes` | `"42 MB"`, `"42mib"`, `"1.5 GiB"`, `"1,005.03 MB"`, `"42"` |
| `comma` | `(n: Int64) -> String` | `"1,234,567"`, `"-1,000"` |
| `ordinal` | `(n: Int) -> String` | `"1st"`, `"2nd"`, `"3rd"`, `"11th"`, `"22nd"` |
| `rel_time` | `(then: Instant, now: Instant) -> String` | `"now"`, `"3 minutes ago"`, `"2 hours from now"`, `"a long while ago"` |
| `rel_time_labeled` | `(a: Instant, b: Instant, before: String, after: String) -> String` | `rel_time` with your own words for "ago" and "from now" |
| `time` | `(then: Instant) -> String uses { Clock }` | `rel_time` against `clock.now()` |
| `duration` | `(d: Duration) -> String` | `"1h 30m"`, `"2h 5s"`, `"45s"`, `"250ms"`, `"0s"` |
| `InvalidBytes` | `error InvalidBytes(input: String, reason: String)` | What `parse_bytes` fails with |

### Sizes

One decimal is shown below 10 and none from 10 up, after rounding to tenths (`1500` is `"1.5 kB"`, `9999` is `"10 kB"`). A whole number with a half rounds to even, as Go's `%.0f` does (`10500` is `"10 kB"`). A negative size gets a leading `-`.

`parse_bytes` reads digits (with `,` separators and one `.`), optional spaces and a unit, ignoring ASCII case. The final `B` of a unit may be left out (`42M`, `42Mi`), and no unit means bytes. A fraction of a byte is truncated. More than 2^63 - 1 bytes fails.

### Relative time

The thresholds are those of go-humanize: below 1 second is `"now"`, then seconds, minutes, hours, days, weeks, months and years. A month is 30 days and a year is 360 days (12 such months), so `rel_time` describes a length, not a calendar span. From 37 years on it is `"a long while ago"`.

### Durations

`duration` lists the non-zero hours, minutes and seconds, largest first, separated by spaces. Hours are not grouped into days. Milliseconds are shown only below one second, and dropped (truncated) from one second up. A negative duration gets a leading `-`.

### Differences from go-humanize

- Sizes take `Int64` (Go takes `uint64`), so they reach 8 EiB, and negative sizes are accepted
- `ordinal` uses the absolute value for the suffix: `"-1st"` (Go gives `"-1th"`)
- The power of 1000 or 1024 is found by comparison, not by `math.Log`, so the result does not depend on the target's `log`
- `parse_bytes` reads ASCII digits only
- `SI`, `Ftoa`, `Commaf` and the big-number functions are not ported; `duration` is new

## Testing

```sh
emela test                 # js
emela test --target native
emela test --target wasm
```

## Releasing

Commits follow Conventional Commits. Every push to main updates a release PR (release-please); merging it bumps `Pome.toml`, tags `vX.Y.Z` and publishes a GitHub Release. In 0.x, `feat!:` and `fix!:` bump the minor version, and `feat:` and `fix:` the patch version.

## License

MIT
