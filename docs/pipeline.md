# How the pipeline works, and why

[`build-scan-publish.yml`](../.github/workflows/build-scan-publish.yml) is a
reusable workflow: one image per call. These notes explain the choices in it,
most of which came from something going wrong.

## The image that is pushed is the image that was scanned

Each image is built once, loaded into the runner's Docker, smoke-tested,
scanned, and only then tagged and pushed. Nothing is rebuilt between the scan
and the push.

## One job per platform, on a native runner

A multi-platform `docker build` can't be loaded and scanned locally before it
is pushed, so each platform gets its own job: `linux/amd64` on
`ubuntu-latest`, `linux/arm64` on `ubuntu-24.04-arm`. Nothing runs under QEMU,
so the arm64 smoke test exercises a real arm64 image on arm64 hardware, and
the job refuses to build if the runner's architecture doesn't match. (GitHub's
arm64 runners are free for public repositories.)

Each platform job runs the whole chain on its own: build, smoke test, report,
gate, diff, and a push of a plain image manifest (`--provenance=false
--sbom=false`) under its own **arch tag**, `sha-<12>-amd64` or
`<YYYYMMDD>-arm64`. The arch tag is not what anyone pulls; nothing people pull
moves until the publish job runs.

The `platforms` input (default `linux/amd64,linux/arm64`) lets an image drop
a platform, for a base with no arm64 build.

## Joining the platforms

The publish job runs only after every platform job passed. It creates the
real tags (`sha-<12>` or the date, `latest`, and any `extra-tags`) with
`docker buildx imagetools create` from the arch images, by digest. The result
is one OCI index that references each platform's plain manifest. If any
platform fails its build, smoke test or gate, no tag moves, even if the other
platform already pushed its arch tag (that orphan is pruned later).

The index digest is the one `imagetools create` reports, and each arch image's
digest is the one its own push reports. Neither is read back from a tag,
because another run for the same commit can push the same tag.

Only one publish job runs at a time for each image. Two runs' joins, prunes
and verifies must not interleave: one could prune a platform image the other
is about to put in its index, or put a tag back over the other's. While one
publish runs, GitHub keeps one more waiting and cancels an older waiting one;
the newer run publishes, and the cancelled run's arch tags are pruned later.

## The gate blocks only on findings you can act on

The gate runs Trivy with `--ignore-unfixed`. A finding with a fix available
means the rebuild should already have pulled the fix in, so a hit is a real
signal: a pinned version, a held-back package, or a vendored binary built with
an old toolchain. A finding with no fix yet would block every build until
upstream ships one, so it goes to the report instead.

OS packages and language packages get separate thresholds
(`gate-os-severity`, default CRITICAL/HIGH/MEDIUM; `gate-library-severity`,
default CRITICAL/HIGH). A base image can be held to MEDIUM. A Go binary's
standard library often can't, until the next Go release.

Narrowing the OS gate to CRITICAL/HIGH is tempting when it gets noisy. That
exact setting once let 52 fixable MEDIUMs through on one image.

Accepted findings go in a `.trivyignore` with a reason and a date, and only
for a finding nothing in the repository can fix.

**Nothing that can fail goes above the gate**, other than the build and the
smoke test. An earlier version uploaded SARIF before the gate; the upload hit
a permission error, which skipped the gate and the publish entirely.

## The report, the gate and the diff use the same Trivy and the same DB

The report step installs Trivy and downloads its vulnerability DB into a cache
directory in the workspace. The gate and the diff call the same binary with
`--skip-db-update` against that cache. Different Trivy versions disagree:
0.64 and 0.70 differed by eight findings on an identical image. Different DB
downloads can disagree too, and a failed second download used to kill the
diff step with no output.

## Nightly rebuilds don't publish no-ops

The nightly run exists to pick up base-image and package fixes. But
`apt-get update` and `apk upgrade` rewrite package indexes on every build, so
each rebuild has a new layer digest even when nothing changed. Publishing all
of those would push a new version every night, and with a 10-version prune
window, a week and a half of history would be gone.

So on scheduled runs the workflow lists every package in the candidate and in
the published `latest` for that platform (from Trivy, which also sees vendored
binaries and works on images with no package manager) and skips the push when
the lists match. Pushes and manual runs always publish: a changed entrypoint
script changes the image without changing a package.

The decision is per platform. If only arm64's packages changed overnight, the
new index takes the new arm64 image and the amd64 image already under
`latest`, and the prune keeps that amd64 image for as long as any kept index
references it. If no platform changed, nothing is published, unless the
platforms under `latest` differ from the ones the run builds (a caller just
set `platforms: linux/amd64`, say). Then the run publishes an index of the
selected platforms' current images, so the opt-out takes effect.

The reused image is the one under `latest` when the publish job runs, not
when the build started, so a run that waited never steps a platform back to
an older image. The join checks that every image it references still exists
before it creates the index.

## Alerts fire only when CVEs were resolved

A new image is not by itself a reason to restart a database. The diff compares
CVE IDs between the candidate and the published image (per CVE, not per
package row, so one CVE in seven util-linux packages is one line), and the
alert fires only when the new image resolves something. Every alert carries a
concrete reason to pull. Its colour follows the highest resolved severity.
Each CVE in it names the platforms it was fixed on, because a fix that landed
only on arm64 is no reason to restart an amd64 host.

## Tags

- Builds of a commit get `sha-<12>`.
- Nightly rebuilds get `<YYYYMMDD>`. They rebuild the same commit against
  newer packages, so reusing `sha-<commit>` would overwrite it daily and stop
  it meaning "the build of that commit".
- `latest` and any `extra-tags` move on every publish.
- Each platform image of a build is also tagged `<sha-or-date>-<arch>`. These
  stay tagged for as long as the build is kept.

All of them but the arch tags point at the multi-arch index.

## Pruning, and the traps in it

GHCR counts every manifest as a version: a multi-arch build is three (the
index and two platform images), and only the index carries the tags people
pull. Pruning by version count or by "untagged" therefore deletes platform
images from under indexes that are still tagged, and a digest pin to such an
index then fails with `manifest unknown`. That happened with the old
attestation indexes (ForgeDB's acme-companion pin, 2026-12-04), and is why
#7 went to plain single-platform manifests for a while.

So the prune is index-aware, and written out in the workflow rather than
using `actions/delete-package-versions`:

- A **build** is a version that carries a tag other than an arch tag: the
  index of a multi-arch build, or the plain manifest of a build from before
  multi-arch. `keep-versions` counts builds, newest first, so the default of
  10 keeps ten builds however many GHCR versions they take up. The build
  holding `latest` or any tag of the current run is always kept.
- Every manifest a kept index references is kept, whatever its own tags say.
  That covers the platform images, and an older image that a nightly run
  reused for an unchanged platform.
- Everything else goes, with three exceptions: anything the current run
  pushed or referenced (the packages API can list a version pushed seconds
  ago with no tags yet; this used to delete `latest`), anything created in
  the last six hours (another run's arch images still waiting for their
  index), and the newest `keep-untagged` untagged versions.
- If a kept index can't be read, the referenced set is unknown, and nothing
  is deleted.
- `ignore-versions` in `actions/delete-package-versions` matched the version
  *name*, which for a container is its digest, not its tag, so `^latest$`
  never protected anything. The prune here works from tags and references.

On pull requests, the prune only writes what it would delete to the run
summary.

## Verify after pruning

The last step reads each pushed tag back from the registry and compares the
digest. A missing or wrong index tag is re-pointed at the index; an arch tag
that moved is reported. Then it checks the index holds exactly the platforms
that were built, pulls each platform from it as a host of that architecture
would, and reads every platform image referenced by every kept build. Any of
those that is gone (`manifest unknown`) fails the run and alerts, because a
digest pin to that build no longer pulls. Indexes from before multi-arch,
which already lost platform images to the old prune, only warn. If the prune
could not list the package's versions, the kept builds are unknown, so the
run warns that only this build's platform images were checked.

## Smoke tests

A scan says nothing about whether the image still works. Each image has a
`smoke-test.sh` that runs it for real and checks its hardening:

- **mariadb**: initialises, creates the user and database, accepts a TCP
  write and read, goes healthy, runs as mysql, has no setuid binaries, shuts
  down cleanly on SIGTERM.
- **nginx-proxy**: docker-gen picks up a backend by `VIRTUAL_HOST` and drops
  it when it goes away; the HTTP/2 patch holds; acme-companion's reload
  command works; no bash, openssl, apk or curl.
- **acme-companion**: issues a real certificate from Pebble over HTTP-01
  through nginx-proxy, which then serves it; dropped tools are gone; acme.sh
  and docker-gen are the pinned versions.
- **airflow**: parses and runs a Bash and Python DAG, migrates a real
  Postgres metadata database, brings up the webserver and scheduler until
  `/health` reports both healthy, and starts as an arbitrary uid; no sudo,
  setuid binaries, docker CLI or uv; the shipped constraints file matches
  what is installed.

All four check that `docker stop` finishes well inside the 10 second kill,
which catches a PID 1 that ignores SIGTERM. Each smoke test runs once per
platform, on that platform's runner.

## Supply chain

- Every action is pinned to a full commit SHA, with the version in a comment.
  Dependabot updates both.
- Go tools are built from source with pinned modules (`tools/go.mod`, with
  `go.sum`), rather than copied out of other images.
- acme.sh comes from a release tarball checked against its SHA-256.
- Base images are pulled fresh on every build (`--pull`).

## Private repositories

On a private repository, Code Scanning needs GitHub Advanced Security, and
`github/codeql-action/upload-sarif` fails without it, so the report is kept as
a build artifact instead. On a public repository you can add a SARIF upload
after the gate (with `security-events: write`).
