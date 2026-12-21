# Distro-native Prefix integration

This document defines the intended integration boundary between
[linux-distro-stage3](https://github.com/Interested-Deving-1896/linux-distro-stage3)
and
[linux-distro-prefix](https://github.com/Interested-Deving-1896/linux-distro-prefix).

## Ownership and relationship

```text
linux-distro-stage3
  (distro-native rootfs bootstrap)
        |
        | exact artifact reference + verified digest
        v
linux-distro-prefix
  (distro-native Prefix construction)
        |
        | Prefix artifact + manifest + digest
        v
downstream consumers, including penguins-eggs-prefix
```

Stage3 owns the creation of distro-specific rootfs bootstrap artifacts.
Prefix owns the optional construction of a target distro's own Prefix
environment. The selected distro must select the actual Prefix adapter,
bootstrap/package manager, package database, ABI, filesystem layout, and
lifecycle semantics.

Gentoo Prefix/Portage may be one optional Prefix adapter. It is not the common
implementation and must not be used to produce a Gentoo environment that is
merely labelled as Debian, Ubuntu, Devuan, Arch, Fedora, Alpine, Void, or
openSUSE.

## Artifact handoff contract

A Prefix request should consume an exact Stage3 artifact identity:
- source repository and immutable Stage3 commit;
- distro, release, and architecture;
- artifact filename and SHA-256 digest;
- Stage3 adapter/recipe identity and provenance manifest.

A floating `releases/latest` lookup is not sufficient for a reproducible
build. The Prefix builder must verify the downloaded artifact digest before
extraction and reject target mismatches.

The Prefix output must identify the actual target distro/release/architecture,
Prefix adapter and recipe revision, package database identity, bootstrap
artifact digest, toolchain identity, output digest, and provenance.

## Current implementation status

The current linux-distro-prefix build script is still Gentoo-specific. It
downloads Gentoo's bootstrap-prefix.sh, uses Portage/ebuild operations, and
defaults to /usr/local/gentoo regardless of the requested distro. It also
selects the Stage3 base through a moving latest-release lookup unless a local
tarball is supplied.

Accordingly:
- non-Gentoo Prefix support is not currently implemented or qualified;
- the current script must not be described as producing native Prefix
  environments for every distro in its advertised list;
- the distro-native adapter contract is a target for implementation, not a
  claim of current capability.

The required redesign is tracked in
[linux-distro-prefix issue #8](https://github.com/Interested-Deving-1896/linux-distro-prefix/issues/8).

## Downstream consumers

A downstream consumer such as penguins-eggs-prefix may consume only a
verified Prefix artifact whose manifest identifies the target distro and
adapter. It must not infer distro compatibility from an archive filename or
from the presence of a Stage3 tarball.

## Safety and reproducibility

- Build only in a disposable, isolated worker.
- Do not install packages on the worker host or write to host-global prefix
  locations.
- Do not change host binfmt state or mount host devices.
- Pin bootstrap scripts, package repository snapshots, patches, and toolchain
  identities.
- Keep build, qualification, signing, publication, mirror propagation, and
  deployment as separate lifecycle states.
