# Agent notes for `regulad/scoop-regulad_patched`

This is the `regulad_patched` scoop bucket. [README.md](README.md) says what it
holds and how to add it.

## What belongs here

- Only builds of other projects with our unmerged pull requests. Our own
  software, and other projects' software as they release it, go in
  `regulad/scoop-regulad`.
- A package has the name of the upstream package it stands in for, such as
  `ltex-ls-plus`, and the bucket tells the two apart:
  `regulad_patched/ltex-ls-plus`. Its version says what it carries:
  `<version>-pr<N>.pr<M>-<timestamp>-<build>`, such as
  `19.0.1-pr233.pr234-20261203.150828-1`, the upstream version it builds
  toward, each pull request it carries, in order, then the build's timestamp.
  A change that has no pull request yet goes by its branch's name until it
  has one, as in `0.4.1-pr154.project-relative.20261204162759`. So the bucket
  holds one build of each package, and a build with another set of pull
  requests is an update of the same package. `regulad/homebrew-tap` names the
  same build `ltex-ls-plus@19.0.1-pr233.pr234`, as brew's `@` formulae are
  variants of a package; in a scoop app's name, `@` picks a version of that
  app instead (`parse_app` in scoop's `lib/core.ps1`).
- A Java project's build installs a Maven snapshot, which a Jenkins job
  (`regulad/jobs`) builds from the fork's `combo/<N>-<M>` branch, or from the
  pull request's own branch when it carries only one. The job deploys it to
  Nexus's `maven-snapshots` under the project's own coordinates, as
  `<version>-pr<N>.pr<M>-SNAPSHOT`. The manifest pins one snapshot, by its
  timestamped version and its hash, so a rebuild of the same pull requests is
  an ordinary update of the same package.
- Another project's build installs a release of the fork, which the fork's
  orphan `ci` branch builds from its combo branch and publishes, with a
  `.sha256` beside each archive for `autoupdate`: `codebook-lsp` installs
  `regulad/codebook`'s releases of `combo/154-project-relative`. The version
  ends with the source commit's time.
- Its commands are the upstream package's, and scoop has no way to declare a
  conflict. Scoop won't install an app whose name is already installed from
  another bucket, so `regulad/dotfiles` uninstalls one before it installs the
  other.
- Once upstream has released every pull request a package carries, the
  package goes.
