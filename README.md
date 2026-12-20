# codeowners-comparison

How CODEOWNERS libraries and tools match files, compared with GitHub itself, and how fast they are on a real repository.

[`data/github.txt`](data/github.txt) records which files GitHub says a CODEOWNERS line owns, for 4,185 lines and paths. Each case is one line, a path and GitHub's answer:

```
<CODEOWNERS line> | <file path> | <1 if the line owns the file, else 0>
```

They were recorded from a private test repository, by reading which rule GitHub shows as owning each file, or for the whitespace cases, which lines its errors API rejects. The cases cover the parts of GitHub's matching that its docs don't spell out, like `!`, `?`, `**`, escapes, brackets, comments and whitespace.

[`examples/CODEOWNERS`](examples/CODEOWNERS) is an example file with a commented rule for each of those quirks, and notes on which of five other libraries get each one wrong.

## Results

| Library | Language | Version | Agrees with GitHub |
|---|---|---|---|
| [gh-codeowners](https://github.com/chdsbd/gh-codeowners) | Rust | `9afe130` | 4185/4185 |
| [codeowners-tool](https://github.com/jordonpeterson/codeowners-tool) | Go | 1.0.1 | 4049/4185 |
| [sbdchd/codeowners](https://github.com/sbdchd/codeowners) | Python | 0.9.0 | 4039/4185 |
| [codeowners-rs](https://crates.io/crates/codeowners-rs) | Rust | 0.1.1 | 4032/4185 |
| [jjmschofield/github-codeowners](https://github.com/jjmschofield/github-codeowners), which the fork is based on | Node | 0.2.1 | 4032/4185 |
| [hmarr/codeowners](https://github.com/hmarr/codeowners) | Go | `11d3ff2` | 4028/4185 |
| [codeowners-deadzone](https://www.npmjs.com/package/codeowners-deadzone) | Node | 0.1.1 | 4020/4185 |
| [chdsbd/github-codeowners](https://github.com/chdsbd/github-codeowners), a fork of `@snyk/github-codeowners` | Node | `bb24c2a` | 4012/4185 |
| [softprops/codeowners](https://crates.io/crates/codeowners) | Rust | 0.1.3 | 3993/4185 |
| [codeowners-audit](https://github.com/watson/codeowners-audit) | Node | 2.9.0 | 3991/4185 |
| [codeowners-validator](https://github.com/mszostok/codeowners-validator) | Go | 0.7.4 | 3990/4185 |
| [beaugunderson/codeowners](https://github.com/beaugunderson/codeowners) | Node | 6.0.0 | 3988/4185 |

## Speed

Time to check a whole repository, with each tool doing its closest equivalent: counting the files each rule owns, listing each file's owner, or finding unowned files and rules that match nothing.

The repository is [getsentry/sentry](https://github.com/getsentry/sentry) at `063a6cb`, with its own CODEOWNERS (773 rules) and 22,256 files.

Measured on 2026-12-20 with Node 24. Each tool ran by itself, 11 times, or once if it took over 10 s. The Mac is an M1 Pro, and its times are medians of three rounds. Linux is five Cloudflare Containers with 4 vCPUs (AMD EPYC), and its times are medians across them. Versions are the ones above, except that hmarr/codeowners is 1.2.1 and codeowners-rs is the command at `bf0ecb4`.

CPU is processor time added up over every core, so it is more than the elapsed time for tools that use several. The `git ls-files` row includes running `git ls-files`. The gh-codeowners commands read the same list from git's index themselves.

| Tool | What it computes | Mac | Mac CPU | Linux | Linux CPU |
|---|---|---|---|---|---|
| gh-codeowners `list` | files each rule owns | 14 ms | 12 ms | 18 ms | 18 ms |
| gh-codeowners `check --unused` | problems, including rules matching nothing | 13 ms | 11 ms | 18 ms | 17 ms |
| `git ls-files` piped to codeowners-rs | owner of each file | 55 ms | 314 ms | 34 ms | 109 ms |
| codeowners-rs, walking the tree | owner of each file | 101 ms | 680 ms | 68 ms | 223 ms |
| beaugunderson/codeowners `audit` | owner of each file | 356 ms | 421 ms | 363 ms | 458 ms |
| hmarr/codeowners | owner of each file | 401 ms | 399 ms | 430 ms | 433 ms |
| codeowners-validator, `files` check | rules matching no files | 810 ms | 6.7 s | 248 ms | 695 ms |
| codeowners-audit | unowned files and other checks | 1.3 s | 1.3 s | 2.6 s | 2.7 s |
| codeowners-tool `audit` | 12 checks, including rules matching nothing and shadowed rules | 1.4 s | 1.4 s | 1.7 s | 1.7 s |
| snyk fork `audit` | owner of each file | 13 s | 16 s | 25 s | 27 s |
| jjmschofield/github-codeowners `audit` | owner of each file | 14 s | 15 s | 25 s | 29 s |
| codeowners-deadzone `scan` | coverage, unused and shadowed rules | 70 s | 70 s | 123 s | 123 s |

The repository is fetched without file contents and checked out as empty files, which is all the tools read. To run it:

```bash
(cd node && npm ci)
uv run bench.py --gh-codeowners path/to/gh-codeowners
```

It needs git, cargo, go and npm on `PATH`, and installs the other tools at pinned versions. `--work DIR` keeps the repository between runs.

## Running it

```bash
uv run compare.py
```

It prints how often each library agrees with GitHub, and the cases where it doesn't, grouped by CODEOWNERS line. `--limit N` sets how many lines to show for each library. It needs git, cargo, go and npm on `PATH`, and skips a library if cargo, go or npm is missing, unless you pass `--require-all`. It exits with status 1 if gh-codeowners disagrees with GitHub.

Each library has a small driver that prints a verdict for every case: `1` if the line owns the file, `0` if not, `E` if the library reports that it rejects the line, and `P` if it panics. The sbdchd/codeowners and softprops/codeowners drivers print `0` for a rejected line, and gh-codeowners prints `E` for a line GitHub accepts but never matches too. Anything but `1` counts as owning nothing.

- [`rust/`](rust) runs gh-codeowners, codeowners-rs and softprops/codeowners.
- [`go/`](go) runs hmarr/codeowners.
- [`node/`](node) runs the `@snyk/github-codeowners` fork, jjmschofield/github-codeowners, beaugunderson/codeowners, codeowners-deadzone and codeowners-audit.
- [`clis.py`](clis.py) runs codeowners-validator and codeowners-tool, which are only usable as commands. It builds them with `go install`, then runs them on small repositories made from the cases. On macOS, codeowners-validator ignores case, so it scores lower than on Linux, and codeowners-tool needs `TMPDIR` on a case-sensitive volume. codeowners-validator's `files` check reports rules that match no files, so each case gets a repository with just that file. codeowners-tool's `snapshot` lists each committed file's owners, so each CODEOWNERS line gets a committed repository with its paths.
- sbdchd/codeowners runs inside `compare.py`.
