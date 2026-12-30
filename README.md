# cpp-utilities

## profile-catalogue

A [Pkl](https://pkl-lang.org) package that describes C and C++ build profiles
and renders the files CMake and vcpkg need to build them.

A profile is one value on each axis: system, arch, compiler, build type, IPO,
sanitizer, instrumentation, target CPU, C++ and C standard, GNU extensions,
`import std`, reflection, precompiled headers, generator and compiler
launcher. Every axis is a Pkl enum, so a value outside it fails to evaluate.
`catalogue/rules.pkl` refuses combinations that cannot build, such as two
runtime sanitizers together, or reflection on a compiler without it.

From a list of profiles, `catalogue.files` renders:

- **preset shards** under `cmake/presets/`: one hidden configure preset per
  axis value, and one hidden preset per profile that inherits them;
- **a toolchain file**, `ProfileToolchain.cmake`, that picks the compilers and
  sets flags from the profile;
- **vcpkg overlay triplets**, one per profile, that chainload the toolchain
  file with the axes that change a library's ABI;
- **a CMake check module**. `ProfileRules.cmake` runs before `project()` and
  refuses a configure whose profile breaks a rule, whose axis values don't
  spell its name, or whose generator or launcher is ruled out.
  `ProfileCheck.cmake` runs after `project()`. It checks the compiler's ID and
  version, or the clang-p2996 commit, against the preset name. It checks the
  settings and flags, and runs the compiler-flag, linker-flag and IPO checks.
  A refusal or mismatch stops configure, including one made through a user
  override.

### Use

```pkl
// PklProject
dependencies {
  ["profile-catalogue"] { uri = "package://pkg.pkl-lang.org/github.com/ray-manaloto/cpp-utilities/profile-catalogue@0.2.1" }
}
```

```pkl
import "@profile-catalogue/catalogue.pkl"
import "@profile-catalogue/profile.pkl"

local profiles = List(new profile.Profile { system = "linux"; compiler = "gcc16_2_0" })

output {
  files {
    for (path, body in catalogue.files(profiles, new catalogue.Layout {})) {
      [path] { text = body }
    }
  }
}
```

Run it with `pkl eval -m . <file>.pkl`, and include
`cmake/presets/profiles.json` from your `CMakePresets.json`. `fixture/` is a
worked example.

### Develop

The user-level [mise](https://mise.jdx.dev) configuration supplies Pkl, CMake,
Ninja, check-jsonschema and vcpkg. It sets `VCPKG_ROOT` for the standalone
vcpkg bundle. The project defines tasks only. The compilers come from `PATH`.
The check module refuses a compiler whose version differs from the profile.

| Task | What it does |
| --- | --- |
| `mise run test` | `pkl test`: facts on the axes and rules, and golden examples of every rendered file |
| `mise run fixture:generate` | regenerates the fixture's generated files |
| `mise run fixture:fresh` | fails if the committed generated files are stale |
| `mise run fixture:schema` | validates the generated presets against CMake's presets schema |
| `mise run fixture:build` | configures, builds and tests each fixture preset this machine can run |
| `mise run fixture:refusals` | checks that configure refuses ruled overrides (macOS) |
| `mise run registry:check` | fails if `ports/` and `versions/` disagree (vcpkg's own verifier) |
| `mise run registry:test` | checks that `registry:check` refuses a stale or missing version entry |
| `mise run registry:consume` | installs the ports through a manifest pinned to HEAD and builds against them |
| `mise run check` | all of the above |

## vcpkg registry

This repository is also a vcpkg git registry: `ports/` holds the ports and
`versions/` their version database. The first port is `gch-small-vector`.

### Use

Pin the registry in your `vcpkg-configuration.json`. `baseline` is a commit of
this repository; `reference` limits which ref vcpkg follows.

```json
{
  "registries": [
    {
      "kind": "git",
      "repository": "https://github.com/ray-manaloto/cpp-utilities",
      "baseline": "<commit sha>",
      "reference": "<branch or tag the commit is on>",
      "packages": ["gch-small-vector"]
    }
  ]
}
```

### Release a port version

1. Add or change the port under `ports/<name>/`; bump `version` or `port-version`.
2. Commit it, then run `vcpkg x-add-version --all` with the pinned vcpkg and commit
   the `versions/` changes. A version entry holds the git tree of the port's
   directory, so the port must not change after its entry is recorded.
3. `mise run registry:check`, `registry:test` and `registry:consume` pass.
4. Tag the commit `vcpkg-registry@<x.y.z>` and publish a release. Consumers move
   `baseline` to a commit on that tag.

## New scripts

Pushes are checked for new one-off scripts and copied code (hk step `script-reuse`). Use an existing tool or shared code instead; with a good reason, add `Reuse-Justification: <reason>` to the last paragraph of a commit message. Nobody has to approve it. To check before a push: `hk run pre-push --step script-reuse </dev/null`.
