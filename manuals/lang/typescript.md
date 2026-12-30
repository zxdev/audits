---
paths:
  - "**/*.{ts,tsx,mts,cts}"
  - "**/*.{js,jsx,mjs,cjs}"
---
# TypeScript and JavaScript: language part

Sits on top of the main manual, which holds the method. This page only adds what is specific to TypeScript. "Tested" means run on Node 26 with TypeScript 6.0.

**Standing orders.** The platform and Node's built-ins first; a package is a proposal, with its transitive count and install scripts stated. Use the package manager whose lock file is in the repo, and never leave a second lock file behind. No new `any`, `as`, `!` or `@ts-ignore` without a reason you can state. Do not loosen `tsconfig.json` to get to green.

## Look first

`package.json` scripts and `engines`, the lock file, and `tsconfig.json`: is `strict` on, and is `noUncheckedIndexedAccess`? Then find what actually runs the code. Node, bundlers and most test runners **strip types without checking them**: Node ran a file with a plain type error, and vitest passed one (both tested). Only `tsc` checks types.

## Where the risk lives

Types vanish at run time, so every edge of the program is unchecked. Spend here:

- **`as` and `JSON.parse` are promises, not checks.** `JSON.parse(s) as User` accepts anything (tested). Validate at the boundary: network, storage, environment variables, URL parameters, `postMessage`.
- **Array access lies.** `a[5]` is typed `number` and is `undefined`, even under `strict` (tested). `noUncheckedIndexedAccess` fixes it.
- **Floating promises.** `forEach(async …)` returns before any of the work is done (tested). A rejected promise nobody handles ends a Node process with exit code 1 (tested); in a browser it is only a console line. `Promise.all` leaves the other calls running when one fails.
- **Loose values.** `0 || 5` is 5, use `??`; `Number("")` is 0; `parseInt("12abc")` is 12; `[10, 9, 1].sort()` gives 1, 10, 9; integers above 2^53 lose digits in `JSON.parse` (all tested).
- **Shared objects.** Spread copies one level only. A `/g` regex remembers its position, so the same `test()` alternates true and false (tested). A method passed as a callback loses `this`.
- **Dates.** Months start at 0, and `new Date("2026-01-01")` is UTC while `new Date("2026-01-01T00:00")` is local time.
- **Hostile input.** `innerHTML` and `dangerouslySetInnerHTML`, prototype keys in a merge (`__proto__`, `constructor`), slow regexes, paths and shell commands built from strings, and secrets in a browser bundle: anything shipped to the client is public.
- **React.** Missing effect dependencies, effects with no cleanup, a slow response overwriting a newer one, array index as `key` on a list that reorders, state mutated in place.

## Verify

- `npx tsc --noEmit` **and** the tests: neither covers the other. A build that succeeds may never have checked a type.
- `npx eslint .` with typescript-eslint's **type-checked** config. Tested: the plain recommended config missed a floating promise and an async `forEach`; the type-checked one caught both.
- `npm ci`, not `npm install`, to check that the lock file is what works.
- Behaviour claims: `node -e '…'` takes seconds. For a package, read its source in `node_modules` at the installed version.
- UI you did not open is unverified; say so. Check the console, the failed-request state and the empty state, not only the happy path.

## Boundary rows

`undefined`, `null`, `""`, `0`, `NaN`, empty array, an index past the end, an id above 2^53, a missing or extra field, a rejected promise, a response that arrives after the component is gone, the same click twice.

## Tells

- `as any` or `as unknown as T` to quiet the compiler. Counter: narrow it with a check that runs.
- `?.` on everything. Counter: decide whether it can be missing; if not, fail loudly; if so, handle it.
- `catch (e) { console.log(e) }` and carry on. Counter: handle it, or let it out.
- `useEffect` to work out a value from other values. Counter: compute it while rendering.
- `setTimeout(…, 0)` to fix an ordering bug. Counter: name the ordering you need.
- A package for five lines of code. Counter: write the five lines.
