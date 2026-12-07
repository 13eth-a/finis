# Finis

Finis is a local, read-only CLI for reviewing Terraform retirement plans before approving a deletion or replacement. It reads a saved plan exported with `terraform show -json`; it does not run Terraform, contact a cloud API or modify infrastructure.

This repository hosts the release assets only. The source repository remains private. The v0.1.0 binaries were built from commit `9c4b6e2909a408d8fba184978b2db29c82ccdafb` by [release candidate run 47726943061](https://github.com/13eth-a/nexolutum/actions/runs/47726943061).

## Download v0.1.0

Release page: <https://github.com/13eth-a/finis/releases/tag/v0.1.0>

| Target | Archive | Packaged binary |
| --- | --- | --- |
| Linux x64 | [`finis-0.1.0-linux-x64.tar.gz`](https://github.com/13eth-a/finis/releases/download/v0.1.0/finis-0.1.0-linux-x64.tar.gz) | `finis` |
| macOS Apple silicon | [`finis-0.1.0-osx-arm64.tar.gz`](https://github.com/13eth-a/finis/releases/download/v0.1.0/finis-0.1.0-osx-arm64.tar.gz) | `finis` |
| Windows x64 | [`finis-0.1.0-win-x64.zip`](https://github.com/13eth-a/finis/releases/download/v0.1.0/finis-0.1.0-win-x64.zip) | `finis.exe` |

Download the archive for your target and [`SHA256SUMS`](https://github.com/13eth-a/finis/releases/download/v0.1.0/SHA256SUMS). The archives are self-contained: no .NET runtime or SDK is required. The binaries are unsigned.

## Verify and extract

`SHA256SUMS` lists all three targets. Verify only the archive you downloaded.

```sh
# Linux
curl -LO https://github.com/13eth-a/finis/releases/download/v0.1.0/finis-0.1.0-linux-x64.tar.gz
curl -LO https://github.com/13eth-a/finis/releases/download/v0.1.0/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
tar -xzf finis-0.1.0-linux-x64.tar.gz
```

```sh
# macOS
curl -LO https://github.com/13eth-a/finis/releases/download/v0.1.0/finis-0.1.0-osx-arm64.tar.gz
curl -LO https://github.com/13eth-a/finis/releases/download/v0.1.0/SHA256SUMS
shasum -a 256 --ignore-missing -c SHA256SUMS
tar -xzf finis-0.1.0-osx-arm64.tar.gz
```

```powershell
# Windows PowerShell
Invoke-WebRequest https://github.com/13eth-a/finis/releases/download/v0.1.0/finis-0.1.0-win-x64.zip -OutFile finis-0.1.0-win-x64.zip
Invoke-WebRequest https://github.com/13eth-a/finis/releases/download/v0.1.0/SHA256SUMS -OutFile SHA256SUMS
Unblock-File .\finis-0.1.0-win-x64.zip
$line = Get-Content SHA256SUMS | Where-Object { $_ -like '*finis-0.1.0-win-x64.zip' }
if (-not $line) { throw "missing checksum: finis-0.1.0-win-x64.zip" }
$hash, $file = $line -split '\s+', 2
if ((Get-FileHash $file -Algorithm SHA256).Hash.ToLowerInvariant() -ne $hash) {
    throw "checksum mismatch: $file"
}
Expand-Archive .\finis-0.1.0-win-x64.zip -DestinationPath .
```

The macOS binary is unsigned. A browser download needs the quarantine attribute removed (or use `curl`):

```sh
xattr -d com.apple.quarantine finis-0.1.0-osx-arm64/finis
```

## Run the sample

From the directory containing the extracted folder:

```sh
./finis-0.1.0-osx-arm64/finis --version
./finis-0.1.0-osx-arm64/finis inspect ./finis-0.1.0-osx-arm64/examples/direct-dependency.plan.json
```

Expected `--version` output:

```text
Finis 0.1.0
```

The sample exits **1** and reports:

```text
Retirement candidates (1):
  #2 physicalDeletion [destroy] identity: exact evidence: configuration
Surviving dependents of retirement candidates:
  #1 depends on #2
    recorded in: configuration
    dependency method: declared ordering (depends_on)
    relationship level: declaration
Dependency evidence: configuration
```

The missing-evidence sample exits **2**:

```sh
./finis-0.1.0-osx-arm64/finis inspect ./finis-0.1.0-osx-arm64/examples/deletion-without-dependency.plan.json
```

It keeps `#2` visible with `evidence: unavailable`, reports `(none recorded)` for dependents, lists `#1` and `#3` as surviving without a recorded dependency, and says `The impact of the proposed deletion is unknown, not zero.`

On Windows, use `.\finis-0.1.0-win-x64\finis.exe` and `.\finis-0.1.0-win-x64\examples\...`.

## Published files

```text
6103707e34645dc5927605aa04ed951cc2e346d7aee2e74449f055da126a5b94  finis-0.1.0-linux-x64.tar.gz
17053f800538f9d86544751be342e9e4beb6bf3a9d6a48e051e5675518b00169  finis-0.1.0-osx-arm64.tar.gz
31708d1dab8a3a0ad634628d86f5b148312dcb14d04ec4b4b59933ecb5916422  finis-0.1.0-win-x64.zip
```

The candidate artifact digest was `sha256:18393e15a46f8bf3ca0ed4a240775dadd79289c56f7c88481c15bfaaa0089c32`.

## Scope and license

The inspection assesses declaration-level configuration relationships only. It does not establish instance pairing, runtime traffic, historical dependencies, retirement readiness, approval or physical deletion. An empty dependent result is not evidence that nothing depends on a retirement candidate.

Finis is released under the MIT License. See [LICENSE](LICENSE).
