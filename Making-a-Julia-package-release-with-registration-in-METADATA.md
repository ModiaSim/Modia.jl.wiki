Making a Julia package release with registration in METADATA

- Use [attobot](https://github.com/attobot/attobot) once to automatically make a setup.
- Whenever a new release is made, attobot automatically generates a pull request for METADATA.
- The current METADATA release process is described [here](https://discourse.julialang.org/t/the-current-metadata-release-process/16672). In particular, if a package A shall be released, a Continuous Integration is performed for the package itself and for at most 10 other packages that use A. This process is fully automatic for existing packages, provided no additional comment is made to the pull request.
- If the Continuous Integration of the other packages fail, the upper release bounds of A inside the other packages need to be introduced. An example is given [here](https://github.com/JuliaLang/METADATA.jl/pull/19766/files).