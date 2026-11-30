# package2r

Use this repository as the root of an installable R package. Place the source you want to translate under `legacy/`. The starter package loads in R and has no exported functions.

## Start a port

1. Copy the template to the new repository. In `DESCRIPTION`, set the package name, title, version, maintainers, description and license. The template uses GPL-3. If the new license requires a bundled license file, update `LICENSE` and remove its exclusion from `.Rbuildignore`. Rename `R/package2r-package.R`, update `tests/load.R` and regenerate the help files after removing the old package-level page from `man/`.
2. Place an upstream snapshot in `legacy/<project>/`. Record its URL, release or commit, license and the command used to run its tests. Check which sources and test data you can redistribute before committing them. The R source build excludes `legacy/`.
3. Inspect the public entry points, examples, tests and dependencies. For each feature, record the upstream call, intended R call, expected output and test covering it. Mark unsupported behavior explicitly.
4. Enter the shell from the repository root with `nix-shell --pure`. Nix supplies R and the development packages. Add dependencies discovered during the inventory using the [shell setup instructions](setup-nix-shell.md).
5. Port one public operation at a time into `R/`. Capture a small upstream input and expected result, including the upstream version and how to reproduce it. Exercise the same case in `tests/` using the installed package. Cover empty inputs, missing values, dimensions, indexing, error behavior and numerical tolerance where they affect the result.
6. Document arguments, return values and a runnable example in roxygen comments. Use `@export` for the public interface. Declare runtime packages under `Imports` in `DESCRIPTION`, call them with `pkg::fun()`, and put optional test dependencies under `Suggests`. Regenerate and commit `NAMESPACE` and `man/`. [RAP4MADS package tutorial](https://rap4mads.eu/07-packages.html)

## Check and install

Run these commands from the package root inside the Nix shell. The build reads the name and version from the package metadata.

```sh
Rscript -e 'roxygen2::roxygenise()'
R CMD build .
archive=$(Rscript -e 'd <- read.dcf("DESCRIPTION"); cat(paste0(d[1,"Package"], "_", d[1,"Version"], ".tar.gz"))')
R CMD check --no-manual "$archive"
R CMD INSTALL --library="$PWD/.Rlib" "$archive"
Rscript -e 'library(package2r)'
```

Update the last command to the new package name. Review check results, run a documented example and record any differences from upstream before releasing.

Once published, users can install the repository from GitHub. From a Nix shell with the package dependencies and `remotes` available, replace the repository slug below and install into a project-local library.

```r
remotes::install_github("OWNER/REPOSITORY", lib = ".Rlib",
                        dependencies = FALSE, upgrade = "never")
```
