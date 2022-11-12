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

### GitHub Actions: website generation

The website (https://msberends.github.io/AMR) will be generated automatically if changes are pushed to the `main` branch. This is done using GitHub Actions, and the workflow file can be found here: [`.github/workflows/website.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/website.yaml). The website generation will be done in the latest Ubuntu LTS version and the current release version of R. 

The website will be stored in the `gh-pages` branch.

Since a GitHub Action uses `git pull` to retrieve the repo contents, timestamps of files [will not be preserved](https://git.wiki.kernel.org/index.php/Git_FAQ#Why_isn.27t_Git_preserving_modification_time_on_files.3F). This is a problem, since the ‘Data Set for Download’ vignette (https://msberends.github.io/AMR/articles/datasets.html) relies on timestamps to let users know when a data set was last updated. For this reason, the following code was added to the GitHub Action workflow file:

https://github.com/msberends/AMR/blob/d2edcf51adcb1b2e5dbba811dfc76549d10ffbf6/.github/workflows/website.yaml#L47-L54

### GitHub Actions: all workflow files

This repository contains five GitHub Actions workflow files, each for a different purpose:

| File                                                                                          | Runs when                                                                        | Runs on                                                                                                                          | Purpose                                                                 |
|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| [`check.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/check.yaml)       | Everyday at 1 AM;<br><br>After every push to any branch                          | Ubuntu 22.04 (R 3.0 to R-devel);<br><br>Latest Windows (R 3.6 to R-devel);<br><br>Latest macOS (R 3.6 to R-devel)                | Run `R CMD check`, including all unit tests                          |
| [`check-pr.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/check-pr.yaml) | In every pull request, including updates (not if author is repo member/owner)    | Ubuntu 22.04 (R-release and R-devel);<br><br>Latest Windows (R-release and R-devel);<br><br>Latest macOS (R-release and R-devel) | Run `R CMD check`, including all unit tests                          |
| [`codecovr.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/codecovr.yaml) | After every push to any branch;<br><br>In every pull request, including updates  | Latest Ubuntu (R-release)                                                                                                        | Check code coverage and upload to http://codecov.io/gh/msberends/AMR |
| [`lintr.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/lintr.yaml)       | After every push to any branch;<br><br>In every pull request, including updates  | Latest Ubuntu (R-release)                                                                                                        | Check coding style according to Tidyverse convention                 |
| [`website.yaml`](https://github.com/msberends/AMR/blob/main/.github/workflows/website.yaml)   | After every push to the 'main' branch                                            | Latest Ubuntu (R-release)                                                                                                        | Create website from scratch, with all examples                       |


## Updating the AMR Package

### Add or update a language

Please read the separate Wiki page [Add or Update a Language for Translation](https://github.com/msberends/AMR/wiki/Add-or-Update-a-Language-for-Translation).

This process is also covered when committing a change, since [`data-raw/_pre_commit_hook.R`](https://github.com/msberends/AMR/blob/main/data-raw/_pre_commit_hook.R) contains the full workflow to update language files.

### Update EUCAST/CLSI Guidelines

### Update the Microbial Taxonomy

### Update the Antimicrobial Agents
