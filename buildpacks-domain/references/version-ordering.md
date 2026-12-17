# Version ordering contract (dependency lifecycle)

## Canonical implementation

`libbuildpack.CompareVersions(a, b string) int` in `libbuildpack/versions.go` is
the single Go comparator for dependency versions. Two consumers use it:

- **Staging resolver:** `FindMatchingVersion` / `FindMatchingVersions` in
  `libbuildpack/versions.go`. The semver libraries (`blang/semver` and
  `Masterminds/semver`) only **filter** versions by constraint. Every matched
  slice must be sorted with `CompareVersions` through `sortVersions`; a semver
  library must never decide the winning order.
- **Dependency watchers:** `depwatcher-go/pkg/base.SortVersions` and the
  current-version filter in `internal/factory/factory.go` call
  `libbuildpack.CompareVersions` (directly or through `SortVersions`).

The Ruby task has a translated comparator to keep it aligned until the Track B
port of `update-buildpack-dependency` to Go:

- `buildpacks-ci/tasks/update-buildpack-dependency/version_ordering.rb`:
  `VersionOrdering.compare` and `VersionOrdering::Key`, a Ruby translation of
  `CompareVersions`
- `buildpacks-ci/tasks/update-buildpack-dependency/dependencies.rb`:
  `version_key` returns `VersionOrdering::Key`; `latest?` uses the comparator
- `buildpacks-ci/tasks/update-buildpack-dependency/run.rb`: `sort_versions`
  uses `VersionOrdering::Key`
- Shared fixture: `buildpacks-ci/dockerfiles/depwatcher-go/testdata/version-ordering.json`;
  enforced by Go (`pkg/base/version_ordering_test.go`) and Ruby
  (`spec/tasks/update-buildpack-dependency/version_ordering_spec.rb`)
- Generator: `buildpacks-ci/scripts/generate-ordering-fixtures.rb --write`

Track A/B live in `buildpacks-ci/docs/ruby-to-go/`.

## Ordering rules

`CompareVersions` first trims one optional leading `v` (only this function does;
constraint/exact parsers keep requiring the bare form).

1. **Numeric JEP 322 versions** (`^\d+(?:\.\d+)*(?:\+\d+)?$`):
   - numeric fields compared position by position, missing fields are zero
     (`1.2 == 1.2.0`, `21.0.12` fields compare equal to `21.0.12.0`);
   - numeric build number compared next, absent < `+0` < `+1` < `+2`;
   - trailing field count compared last, so `21.0.12 < 21.0.12.0`, and the
     current Go/JEP order is `21.0.12+10 > 21.0.12.0+1` (build before the
     trailing-zero field-count tie-break).
2. **Everything else** (permissive semver-like fallback):
   - numeric fields are compared first; trailing metadata is split at the
     **first `+`** into pre-release and build parts;
   - pre-release ranks before release; build number (`+N`, JEP) ranks after
     release; non-numeric build metadata is only a deterministic tie-break;
   - numbers inside pre-release words compare numerically
     (`3.13.0rc9 < 3.13.0rc10`, `1.2.3-alpha.9 < 1.2.3-alpha.10`);
   - build metadata never changes pre-release precedence
     (`1.2.3-alpha.1+build < 1.2.3-alpha.2`);
   - fully equal pre-release/build ties fall back to field count;
   - a bare version sorts after the same version carrying metadata
     (`21.0.12+foo < 21.0.12`);
   - unparsable versions sort before every parseable version and as strings
     against each other.

## Ruby alignment status

The Ruby task previously diverged from Go on every shape below:

| Shape | Canonical Go and aligned Ruby `VersionOrdering` |
|---|---|
| Numeric pre-release words (`3.13.0rc9` vs `rc10`) | natural numeric order (`rc9 < rc10`) |
| Pre-release/dash suffix before release (`25.5.0-1371`, `3.13.0a1`) | prerelease before bare release |
| Build metadata on pre-release (`...-alpha.1+build` vs `...-alpha.2`) | pre-release wins before metadata |
| JEP trailing zero field vs build (`21.0.12+10` vs `21.0.12.0+1`) | `+10` newer (build before field-count tie-break) |
| Non-numeric build metadata (`21.0.12+foo` vs `21.0.12`) | metadata sorts before bare |

The shared fixture now covers these shapes and both Go and Ruby suites enforce
it. Remaining intentional policy difference: `Dependencies#latest?` strips build
metadata for non-JRE dependencies so builds only affect `openjdk`, `zulu`, and
`sapmachine`; the Go comparator applies build ordering to every dependency.
No current non-JRE source publishes numeric `+N` builds; remove this gate when
the task is ported in Track B.

`same_dependency_line?` still uses `SemVer.parse` only for version-line
filtering. That gem (`semver2`/XSemVer) matches as an unanchored prefix, so
`25.5.0-1371` and `3.13.0a1` parse as `25.5.0` / `3.13.0`; never use its
comparison as the ordering oracle. The Ruby date-version helper remains only
where task logic needs date recognition.

## Ruby ordering details

- `Dependencies#version_key` returns `VersionOrdering::Key`, a `Comparable`
  wrapper around `VersionOrdering.compare`, so `sort_by` and `max_by` use the
  shared order. Do not return a compound `[SemVer, ...]` key again.
- `run.rb`'s `sort_versions` uses the same key.
- Ruby `VersionOrdering` is a direct translation of Go's algorithms (including
  bytewise digit-run comparison and splitting metadata at the first `+`). Keep
  both files changing together; the fixture only catches differences exercised
  by its cases.

## Verification checklist for comparator changes

Use every step when touching `CompareVersions`, `normalizeSemver`,
`FindMatchingVersion(s)`, watcher sorting, or Ruby dependency ordering.

1. **Table tests + corpus:** update `versions_compare_test.go`. Add the new
   shape as a table entry (both directions) and to `versionOrderingCorpus`.
   Expand by combining dimensions, not only by appending standalone shapes:
   - pre-release (`-alpha.1`, `-alpha.2`, `rc9`/`rc10`, `a9`/`a10`,
     `-preview.7.23376.3`) × build metadata (`+1`, `+sha`, `+10b`, `++10`)
   - leading `v` × JEP build/extra fields
   - extra fields with interior/trailing zeros × build numbers
   - unparsable versions, date versions, dash suffixes (`25.5.0-1371`)
2. **Ordering properties:** keep the corpus antisymmetry + transitivity checks.
   If the corpus grows large, keep a generated cross-product corpus (as done in
   review) and/or a randomized property test.
3. **Staging parity:** add `FindMatchingVersion(s)` cases on **both** semver
   paths (blang from `1.2.x`/`1.x`, Masterminds from `^1.2.3-0`/`>=...`) for every
   ordering rule. Prefer a property test that derives the matched set by probing
   single versions and asserts the result equals the max/sorted matched set under
   `CompareVersions`. This is what catches "semver library wins" regressions.
4. **Shared watcher fixture:** add a case to
   `buildpacks-ci/dockerfiles/depwatcher-go/testdata/version-ordering.json` and
   run `cd dockerfiles/depwatcher-go && go test ./...`. The depwatcher test loads
   this fixture and checks both sorted output and properties.
5. **Cross-language differential check:** run Ruby's real ordering code against
   the fixture/corpus via `spec/tasks/update-buildpack-dependency/version_ordering_spec.rb`
   and, when changing ordering logic, regenerate with
   `bundle exec ruby scripts/generate-ordering-fixtures.rb --write`. The fixture
   is tested by both Go and Ruby; a one-sided change fails the other suite.
   Document and pin any intentional policy divergence.
6. **Suites:**
   - `cd libbuildpack && go test ./...`
   - `cd buildpacks-ci/dockerfiles/depwatcher-go && go test ./...`
   - `cd buildpacks-ci && bundle exec rspec --tag ~fly`
   - `gofmt -l` on changed Go files.

## Common failure modes

- Letting `semver.LessThan` or `sort.Sort` on parsed semver decide the final
  order in `FindMatchingVersion`; valid semver pre-releases compare lexically,
  not naturally (`rc9` vs `rc10`), and build metadata is ignored.
- Treating all trailing metadata as pre-release. Split at the first `+`; semver
  build metadata never affects precedence.
- Testing build metadata only on releases and pre-releases only without build
  metadata; the bug lives in the combination.
- Trusting hand-written fixtures without executing both implementations: the
  buildpacks-ci fixture originally disagreed with Ruby's `version_key` on two
  of its cases. Always run both suites over the shared fixture; never hand-edit
  `expected` without checking both languages.
- Comparing trailing zero extra fields without deciding precedence against the
  build number; Go (`fields -> build -> field count`) and Ruby
  (`fields -> field count -> build`) differ on `21.0.12+10` vs `21.0.12.0+1`.
