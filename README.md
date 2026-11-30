# package2r
This is a template that translates software package into R package.

what to do.

make a README.md with instruction of how to translate package. expand what I wrote below. for links, probably to reduce token usage, do the through first reading then let's just add in useful info to know in the README.md. also update and make AGENTS.md that will optimize in translating software packages. end goal product should be a GitHub repo that will be package ready and can be installed using install GitHub command in R.

important goal is to only have R environment within nix-shell so we don't have any global R or R packages installed.

package source code that we will be translating will be added into the folder within `legacy`.

after checking the code, install nix-shell mode environment by adding R packages that we will need to create the environment for R package. way to do this is in `setup-nix-shell.md`.

implement packages. tutorial is in https://rap4mads.eu/07-packages.html.

