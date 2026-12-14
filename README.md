# BinX packages

The package index for BinX's package manager. **The package manager isn't built yet**: this repository holds its design until it is, and then the index itself.

## How it will work

- A project lists its dependencies in `binx.json`; `binx.lock` pins the exact version and a checksum of each.
- Packages come straight from git repositories, as in Go: `binx add github.com/someone/money@1.2`, `binx update`, `binx remove money`. No package server is needed to start.
- This index lists packages for discovery (name, repository, description, versions) and feeds the [Packages page](http://localhost:2999/packages) of the website.
- **Packages can't declare their own system calls** (`extern fn`): they reach the computer only through the standard library's checked functions. A package that truly needs to call C (a database driver, say) will have to be allowed by name in your `binx.json`.

See the roadmap ([`../docs/roadmap.md`](../docs/roadmap.md)) for where this sits in the plan, and [`../IDEAS.md`](../IDEAS.md) for related ideas.
