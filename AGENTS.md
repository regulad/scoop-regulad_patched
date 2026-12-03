# Agent notes for `regulad/scoop-regulad_patched`

This is the `regulad_patched` scoop bucket. [README.md](README.md) says what it
holds and how to add it.

## What belongs here

- Only builds of other projects with our unmerged pull requests. Our own
  software, and other projects' software as they release it, go in
  `regulad/scoop-regulad`.
- A package is named `<name>-<version>-pr<N>.pr<M>`, such as
  `ltex-ls-plus-19.0.1-pr233.pr234`: the upstream package it stands in for, the
  upstream version it builds toward, then each pull request it carries, in
  order. `regulad/homebrew-tap` names the same build
  `ltex-ls-plus@19.0.1-pr233.pr234`. Scoop has no variants of a package, as
  brew's `@` formulae are: in an app's name, `@` picks a version of that app
  (`parse_app` in scoop's `lib/core.ps1`), so a variant is an app of its own, as
  the Versions bucket's `python311` is.
- It installs a Maven snapshot that a Jenkins job (`regulad/jobs`) builds from
  the fork's `combo/<N>-<M>` branch, or from the pull request's own branch when
  it carries only one, and deploys to Nexus's `maven-snapshots` under the
  project's own coordinates, as `<version>-pr<N>.pr<M>-SNAPSHOT`. The manifest
  pins one snapshot, by its timestamped version and its hash, so a rebuild of
  the same pull requests is an ordinary update of the same package.
- Its commands are the upstream package's, and scoop has no way to declare a
  conflict, so `regulad/dotfiles` uninstalls one before it installs the other.
- Once upstream has released every pull request a package carries, the
  package goes.
