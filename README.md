# `scoop-regulad_patched`

A [Scoop](https://scoop.sh) bucket of other projects' software, built with
regulad's pull requests that upstream hasn't merged yet. Each package has the
name of the upstream package it stands in for, such as `ltex-ls-plus`, and a
version naming the upstream version it builds toward and the pull requests it
carries, such as `19.0.1-pr233.pr234-20261203.150828-1`. It goes once upstream
has released them all.
Software as its own projects release it is in
[`regulad/scoop-regulad`](https://github.com/regulad/scoop-regulad).

```pwsh
scoop bucket add regulad_patched https://github.com/regulad/scoop-regulad_patched
scoop install regulad_patched/<manifest>
```

<!--AI_USAGE_DISCLOSED-->
Anthropic's Claude Code using the model Claude Opus 5.5 was used to accelerate
the iteration of this project.
