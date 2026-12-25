<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-minitest/brand/main/social/go-ruby-minitest.png" alt="go-ruby-minitest" width="720"></p>

# docs — go-ruby-minitest

The documentation site for [go-ruby-minitest](https://github.com/go-ruby-minitest),
built with [Hugo](https://gohugo.io/) and this fleet's [Hextra fork](https://github.com/tannevaled/hextra) — upstream Hextra plus the opt-in features the fleet's sites use. Served at
[go-ruby-minitest.github.io/docs/](https://go-ruby-minitest.github.io/docs/).

## Build locally

```sh
git submodule update --init --recursive   # themes/hextra, pinned at a release tag
hugo server
```

## Versions

Each documented version is its own build under `/docs/<version>/`, and
`/docs/latest/` follows the newest. The version comes from
`params.docs.version` in `hugo.yaml`: `vMAJOR.MINOR.PATCH` is published as
`MAJOR.MINOR`, and `main` as `main`. It is `main` today.

## Benchmarks

The cross-runtime performance harness behind
[`content/en/performance.md`](content/en/performance.md) lives in
[`benchmarks/`](benchmarks/): a self-contained Go driver (`go/`, pins the
published library by pseudo-version — no `replace`), the equivalent
`ruby/minitest.rb` workload, and `run.sh`. See
[`benchmarks/README.md`](benchmarks/README.md).

## Deploy

Pushing to `main` runs `.github/workflows/docs.yml`, which builds the site with
Hugo and replaces that version's path, leaving the other versions alone, on the `gh-pages` branch
(served by GitHub Pages). Pull requests build and check links, and publish
nothing.

## License

BSD-3-Clause — see [LICENSE](LICENSE). Copyright the go-ruby-minitest/docs authors.
