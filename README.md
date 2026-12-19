# BinX packages

The future package index: a list of BinX packages for searching by name, which will also feed the [Packages page](https://binx-lang.org/packages) of the website.

**The package manager itself works today**, without an index: packages come straight from git repositories, as in Go.

```sh
binx init
binx add github.com/someone/money@1.2.0
binx update
binx remove money
```

See [docs/packages.md](https://github.com/binx-lang/compiler/blob/main/docs/packages.md) for how it works: `binx.json`, versions, `binx.lock`, safety, and making your own package.

## What the index will hold

For each package: its name, repository, a one-line description, its versions and its license. Listing a package here won't be required to use it; the index is only for discovery.

## Security advisories

[`advisories.json`](advisories.json) lists known security problems in BinX packages. `binx audit` reads it, and checks every package in a project's `binx.lock`, including the packages that come through other packages:

```sh
binx audit
```

```
money 1.1.0 (github.com/acme/money): BINX-2027-0001
  high: split() can lose a cent on negative amounts
  fixed in 1.2.3: run `binx update money`
  https://github.com/acme/money/security/advisories/1

1 known problem in 1 of 4 packages
```

It exits with 1 when it finds something, so a CI step can stop a deploy. It keeps a copy of the list, for when there's no network.

### Reporting a problem

1. If the problem isn't public yet, tell the package's author privately first (GitHub's "Report a vulnerability" on their repository), and wait for a fix.
2. Then open a pull request here that adds an entry:

```json
{
  "id": "BINX-2027-0001",
  "package": "github.com/acme/money",
  "affected": [">= 1.0.0, < 1.2.3"],
  "fixed": "1.2.3",
  "severity": "high",
  "summary": "split() can lose a cent on negative amounts",
  "url": "https://github.com/acme/money/security/advisories/1"
}
```

- **`id`**: `BINX-<year>-<number>`, the next free number.
- **`package`**: the repository, as `binx add` takes it.
- **`affected`**: version ranges; each is conditions that all hold (`>=`, `>`, `<=`, `<`, `=`). For packages used from a branch, add `"commits"`: the affected commits (at least 7 characters).
- **`fixed`**: the first version without the problem; leave it out when there is none yet.
- **`severity`**: `critical`, `high`, `medium` or `low`.
- **`summary`**: one line, saying what can go wrong.
- **`url`**: optional, where to read more.

Problems in BinX itself (the compiler, the standard library) go to the compiler's [security policy](https://github.com/binx-lang/compiler/security/policy) instead.

## License

Apache License, Version 2.0: see [LICENSE](LICENSE) and [NOTICE](NOTICE).
