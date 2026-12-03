# Niord documentation site

This repository is the published documentation of Niord, the system for Navigational Warnings and
Notices to Mariners. GitHub Pages serves the `master` branch, from its root, at
<https://docs.niord.org>.

## What is here

The root of the repository is the finished site: the output of the guides' build. The sources of
the guides and the build that makes the site are in the base product's repository, under `guides/`,
in the organisation <https://github.com/NiordOrg>. Nothing at the root is written or edited here: a
change to a guide is made in the base product's repository, and each publication replaces the root
whole with the build's new output.

Four things are kept in this repository and are not part of the build's output:

| Path         | What                                                                                    |
| ------------ | --------------------------------------------------------------------------------------- |
| `archive/`   | the manuals and integration documents of the earlier Niord, as they were last published |
| `README.md`  | this file                                                                               |
| `.gitignore` | the files an editor or an operating system leaves behind                                |
| `.nojekyll`  | tells GitHub Pages to serve the files as they are, without a Jekyll run                 |

A publication therefore removes everything at the root except these four and `.git`, and copies
the contents of the built site in.

## The archive

`archive/` holds the user manuals for editors, admins and sysadmins and the documents on the model,
the public API and the message presentation of the earlier Niord: their pages, their PDFs and the
AsciiDoc sources they were made from. `archive/index.html` lists them and is written by hand. The
site's front page links it.

The archived pages are not rebuilt. Each one is marked `noindex` and has a note at its top that
leads to the current guide of the same name.

## Addresses that no longer exist

The site's `404.html` comes with the build. It sends an address under `/new/`, the folder the
guides were published in before they were at the root, to the same address without that folder,
and shows a "page not found" text for any other missing address.
