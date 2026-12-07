# TMCommand package source

This repository is the Sileo/APT source for `com.abdullah.tmcommand`.
It contains packaged builds only, no tweak source.

Add it in Sileo as a source:

    https://ashri-cult.github.io/tmcommand/

## Layout

    pool/com.abdullah.tmcommand/com.abdullah.tmcommand_<version>_iphoneos-arm64e.deb
    Packages, Packages.gz, Packages.bz2, Release     generated, do not edit by hand
    tools/make_index.py                              regenerates the four files above
    CydiaIcon.png                                    repo icon

## Adding a build

Drop the new .deb into `pool/com.abdullah.tmcommand/` and push.
`.github/workflows/publish.yml` regenerates the index, commits it, and deploys
GitHub Pages. Never reuse a version number: Sileo compares them to decide what
counts as an upgrade, and old debs stay in the pool so a downgrade is possible.
