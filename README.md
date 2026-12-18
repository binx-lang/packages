# BinX packages

The future package index: a list of BinX packages for searching by name, which will also feed the [Packages page](http://localhost:2999/packages) of the website.

**The package manager itself works today**, without an index: packages come straight from git repositories, as in Go.

```sh
binx init
binx add github.com/someone/money@1.2.0
binx update
binx remove money
```

See [docs/packages.md](../docs/packages.md) for how it works: `binx.json`, versions, `binx.lock`, safety, and making your own package.

## What the index will hold

For each package: its name, repository, a one-line description, its versions and its license. Listing a package here won't be required to use it; the index is only for discovery.

## License

Apache License, Version 2.0: see [LICENSE](LICENSE) and [NOTICE](NOTICE).
