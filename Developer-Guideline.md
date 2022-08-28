Welcome to the Developer Guideline of the `AMR` R package. This guideline explains about repository workflows and updates of package elements.

**Copyright**

To start, it is important to know that this R package and of its components are licensed under the [GNU General Public License (GPL) v2.0](https://github.com/msberends/AMR/blob/main/LICENSE). This demands that modifications **must be released under the same license** when distributing the package, and that changes made to the code **must be documented** (using [`NEWS.md`](https://github.com/msberends/AMR/blob/main/NEWS.md)).

## Start: General Git(Hub) Workflow

This repository uses Git hooks to support automated generation of R documentation, automated semantic software versioning, and automated export of our data sets for other software (MS Excel, SPSS, SAS, Stata, Apache Parquet, Apache Feather).

### Pre-commit Git hook

All updates to the repository should be done locally using `git commit` (or RStudio) and not the GitHub website, since local commands allow the use of our predefined pre-commit Git hook.

This repository provides automated semantic versioning and R documentation updates by using a pre-commit Git hook. When using `git commit`, a script will be run to increase the version number, update the date and R documentation. **Note:** This only works on Unix systems, such as macOS and Linux. To set this up, run this command when working locally in the repository:

```bash
git config --local core.hooksPath ".github/prehooks"
```

Now, when using `git commit`:

```bash
git commit -am "test commit"
# Running pre-commit hook...
# >>  Updating R documentation...
# >>  done.
# >>  
# >>  Updating semantic versioning and date...
# >>  - latest tag is 'v1.8.1', with 26 previous commits
# >>  - AMR pkg version set to 1.8.1.9027
# >>  - updated DESCRIPTION
# >>  - updated NEWS.md
# >>  
# [main 300b93e] test commit
#  3 files changed, 3 insertions(+), 4 deletions(-)
```

### Git LFS

For the automated export of our data sets for other software, [Git LFS (Large File Storage)](https://git-lfs.github.com/) is required since the files exceed the maximum file size of GitHub of 100 MB. This requires you to have the `git-lfs` software installed alongside `git`. 

For Debian/Ubuntu systems, this can be installed using:

```shell
sudo apt install git-lfs
```

For macOS, using Homebrew for installation:

```shell
brew install git-lfs
```

Otherwise, find the [latest release here](https://github.com/git-lfs/git-lfs/releases/latest).

### GitHub Actions: website generation

The website (https://msberends.github.io/AMR) will be generated automatically if changes are pushed to the `main` branch. This is done using GitHub Actions, and the workflow file can be found here: [`.github/workflows/website.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/website.yaml). The website generation will be done in the latest Ubuntu LTS version and the current release version of R.

### GitHub Actions: checks after each change

This repository contains three GitHub Actions workflow files, each for a different purpose:

| File                                                                                          | Runs when                                                                        | Runs on                                                                                                                          | Goal                                                                 |
|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| [`check.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/check.yaml)       | Everyday at 1 AM;<br><br>After every push to any branch                          | Ubuntu 22.04 (R 3.0 to R-devel);<br><br>Latest Windows (R 3.6 to R-devel);<br><br>Latest macOS (R 3.6 to R-devel)                | Run R CMD CHECK, including all unit tests                            |
| [`check-pr.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/check-pr.yaml) | In every pull request, including updates                                         | Ubuntu 22.04 (R-release and R-devel);<br><br>Latest Windows (R-release and R-devel);<br><br>Latest macOS (R-release and R-devel) | Run R CMD CHECK, including all unit tests                            |
| [`codecovr.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/codecovr.yaml) | After every push to any branch;<br><br>In every pull request, including updates  | Latest Ubuntu (R-release)                                                                                                        | Check code coverage and upload to http://codecov.io/gh/msberends/AMR |
| [`lintr.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/lintr.yaml)       | After every push to any branch;<br><br>In every pull request, including updates  | Latest Ubuntu (R-release)                                                                                                        | Check coding style according to Tidyverse convention                 |
| [`website.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/website.yaml)   | After every push to the 'main' branch                                            | Latest Ubuntu (R-release)                                                                                                        | Create website from scratch, with all examples                       |


## Updating the AMR Package

### Update EUCAST/CLSI Guidelines

### Update the Microbial Taxonomy

### Update the Antimicrobial Agents
