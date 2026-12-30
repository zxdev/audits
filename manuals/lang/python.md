---
paths:
  - "**/*.{py,pyi}"
---
# Python: language part

Sits on top of the main manual, which holds the method. This page only adds what is specific to Python. "Tested" means run on Python 3.14, with ruff 0.17 and mypy 2.5.

**Standing orders.** Standard library first; a package is a proposal, never a surprise in `pyproject.toml` or a requirements file. Use the repo's own environment and package manager (look for `uv.lock`, `poetry.lock`, `requirements*.txt`); never install into the system Python or into another project's virtualenv. Do not raise `requires-python` unasked.

## Look first

`python -V` and `which python`, because an activated virtualenv may belong to another project. Then `requires-python`, the lock file, the ruff, mypy and pytest settings, and which rules those settings switch **off**.

## Where the risk lives

Nothing is checked until the line runs, so an untested branch is an unread branch. Spend here:

- **Type hints are not enforced.** They are comments until a checker runs, and mypy skips the body of any function with no annotations: a call to a method that does not exist passed (tested). Annotate a function before trusting a clean run on it. `Any` spreads silently.
- **Lost errors.** `except Exception: pass`; `return` inside `finally` discards the exception (tested; 3.14 warns); `subprocess.run` ignores a failing command without `check=True`; an exception in `executor.submit` is stored and never shown unless you call `result()`.
- **asyncio.** A coroutine that is not awaited does nothing. A failed `create_task` is reported late, if at all, and the program carries on; keep a reference, or use `TaskGroup`. One blocking call stalls every task (tested). `CancelledError` is not an `Exception`: a bare `except:` swallows it.
- **Shared state.** Mutable default arguments live between calls; closures in a loop all see the last value; module globals are shared across threads and tests. The GIL does not make check-then-act safe.
- **`assert` disappears under `python -O`** (tested). Never use it to check input or permissions.
- **Loose parsing.** `int()` accepts `" 5 "`, `"1_000"` and full-width digits; `"²".isdigit()` is true; `bool` is an `int`; `json.loads` accepts `NaN` and keeps the last of two duplicate keys (all tested).
- **Quiet data loss.** `zip` stops at the shorter input (use `strict=True`); a generator is empty the second time; `round(2.5)` is 2; money in floats.
- **Time.** Naive and aware datetimes cannot be compared, and `datetime.now()` is naive. Use `datetime.now(timezone.utc)`.
- **Hostile input.** `pickle`, `eval`, `yaml.load`, `shell=True` with built strings, SQL by f-string, archive extraction paths, and `requests` calls with no `timeout`.
- **Order.** `set` order for strings changes on every run. Never let it reach output, a hash or a golden file.

## Verify

- `ruff check .` and `ruff format --check .`; then `mypy .` or `pyright`, whichever the repo uses. A clean linter is not a type check.
- `python -X dev -m pytest -W error`: dev mode shows unclosed files and un-awaited coroutines, and `-W error` makes them fail the test.
- Importing a module runs it. After a rename or move, import every module; a missing name on a rare path only shows when it runs.
- Behaviour claims: `python -c '…'` takes seconds. For a package, check the installed version (`python -m pip show <pkg>`) and read its source in `site-packages`.
- Performance: profile first (`python -m cProfile -s cumtime`), then time with `timeit`, repeated.
- Numbers from a dataframe or notebook: check row counts before and after every join and filter, and re-run from a clean kernel.

## Boundary rows

`None`, empty string, empty list, `0` and `False` where the code says `if x:`, NaN, a duplicate key, a naive datetime, non-ASCII text, a file with a byte-order mark, a very deep JSON document, the function called twice.

## Tells

- `except Exception` "for robustness". Counter: catch what you can handle, and let the rest fail loudly.
- `# type: ignore` or `Any` to get to green. Counter: fix the type, or ignore one named rule with the reason.
- `if x:` where `0` or an empty string is valid. Counter: `is not None`.
- A test that mocks the thing it is testing. Counter: mock the boundary, not the logic.
- A class with one method, or a config object with one caller. Counter: a function.
