---
paths:
  - "**/*.go"
  - "**/go.mod"
---
# Go: language part

Sits on top of another main manual, in a repo where Go is not the main language. A mainly-Go repo uses the full Go manual (`claude-code-reasoning-go.md`) instead; never load both. "Tested" means run on Go 1.27.

**Standing orders.** Standard library first; a module is a proposal, never a surprise in `go.mod`. No new `unsafe`, `init()`, package-level mutable state or `replace` line without a reason you can state. Do not raise the `go` line unasked: it changes behaviour as well as the minimum version.

## Look first

`go.mod`: the `go` line decides language behaviour. Tested: the same loop of closures printed 0 1 2 in a 1.24 module and 3 3 3 in a 1.21 one, on the same toolchain. Then `hack/gate.sh` or CI for the pinned tools, build tags, nested modules and `go.work`.

## Where the risk lives

`go vet` passed every tested trap below, so a clean vet is not evidence.

- **Goroutines.** Who stops each one, and what happens to it on cancel? A panic in a goroutine ends the whole program, and a `recover` elsewhere does not help; concurrent map writes are fatal and cannot be recovered at all (both tested). Check `WaitGroup.Add` before the `go` statement, one owner closing each channel, and sends nobody receives.
- **Slice aliasing.** `append` to a sub-slice writes into the original's memory (tested). Use `s[:n:n]` or copy before handing a slice out.
- **Lost errors.** `:=` in an inner block creates a new `err` and the outer one stays nil (tested); `defer f.Close()` drops the write error; a nil pointer returned as `error` is not `nil` (tested).
- **Numbers.** Overflow wraps, and conversions truncate silently: `uint8(300)` is 44, a negative `int` becomes a huge `uint` (tested). Check the range before converting outside input.
- **Loose JSON.** Unknown fields are ignored, duplicate keys keep the last value, and field names match **regardless of case**: `{"admin":false,"ADMIN":true}` sets `Admin` to true (tested). Numbers decoded into `any` lose digits above 2^53.
- **Silent truncation.** `bufio.Scanner` stops at a line over 64 KB and looks finished: one line read out of three (tested). Always check `scanner.Err()`.
- **No default timeout.** `http.Get` and `http.DefaultClient` wait for ever (tested: the timeout is 0). Servers need read, write and idle timeouts too. Close every response body, including on error statuses.
- **Nil maps** read fine and panic on write.
- **Text and order.** `len(s)` and `s[i]` are bytes, not characters. Map order changes between loops; never let it reach output, a hash or a golden file.

## Verify

- `gofmt -l .`, `go vet ./...`, `staticcheck ./...`, `go build ./...`.
- `go test -race -count=1 ./...`; `-count=1` because a cached pass is yesterday's. The race detector sees only the paths the tests run.
- Fuzz anything that parses outside input: `go test -run='^$' -fuzz='^FuzzX$' -fuzztime=30s ./pkg`.
- Behaviour claims: `go doc -src <pkg>.<Name>`, or a ten-line test.
- Performance: `-bench . -benchmem -count=10`, and report the spread.

## Boundary rows

nil slice, nil map, zero-value struct, typed nil in an interface, a context already cancelled, EOF mid-message, a line over 64 KB, `MaxInt64`, a duplicate or differently-cased JSON key, invalid UTF-8, `Close` called twice.

## Tells

- `if err != nil { log; return err }` at every layer. Counter: add context where it is known, handle it once.
- An interface next to its only implementation. Counter: define it where it is used, when a second one exists.
- A mutex or a `time.Sleep` added until the race goes quiet. Counter: name the two accesses and the variable.
- A blanket `recover()`. Counter: let broken invariants fail loudly.
- Channels where a slice and a loop would do. Counter: write the loop.
