## Setting up the Nix shell

You may need to add R packages or other software to the Nix environment. Follow these steps:

1. Update `generate_env.R` to include the R packages you want to install. For syntax guidance, see the [rix package installation guide](https://docs.ropensci.org/rix/articles/installing-r-packages.html).
2. Run `nix-shell -p R rPackages.rix`, then generate `default.nix` by running:
   ```sh
   R -e 'source("generate_env.R")'
   ```
3. Build the updated environment:
   ```sh
   nix-build
   ```
4. Once the build completes, enter the environment by running:
   ```sh
   nix-shell
   ```
