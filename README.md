resume-latex
============

Created using the [moderncv](https://github.com/moderncv/moderncv) LaTeX class.

Building
--------

Needs a TeX distribution with `latexmk` and the `moderncv` package
(e.g. TeX Live: `dnf install texlive-scheme-medium texlive-moderncv latexmk`).

```sh
latexmk -pdf tom-ruttle-resume.tex   # build
latexmk -pvc -pdf tom-ruttle-resume.tex   # rebuild on save
latexmk -c                           # remove intermediate files
```

Without a local install, build in a container:

```sh
podman run --rm -v "$PWD":/w:Z -w /w docker.io/texlive/texlive:latest \
  latexmk -pdf tom-ruttle-resume.tex
```
