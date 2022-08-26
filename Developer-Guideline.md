Welcome to the Developer Guideline of the `AMR` R package. This guideline explains about repository workflows and updates of package elements.

##### Copyright

To start, it is important to know that this R package and of its components are licensed under the [GNU General Public License (GPL) v2.0](https://github.com/msberends/AMR/blob/main/LICENSE). In a nutshell, this means that this package:

- May be used for commercial purposes

- May be used for private purposes

- May **not** be used for patent purposes

- May be modified, although:

  - Modifications **must** be released under the same license when distributing the package
  - Changes made to the code **must** be documented

- May be distributed, although:

  - Source code **must** be made available when the package is distributed
  - A copy of the license and copyright notice **must** be included with the package.

- Comes with a LIMITATION of liability

- Comes with NO warranty

## Start: General Intended Git(Hub) Workflow

### Pre-commit Git hook

All updates to the repository should be done using `git commit` (or RStudio) and not the GitHub website, since local commands allow the use of the following predefined pre-commit Git hook.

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

Furthermore, the large export files in `data-raw/` are too large for GitHub (which allows a maximum file size of 100 MB). The export files for SPSS, SAS and Stata are pushed to this git repo using [Git LFS (Large File Storage)](https://git-lfs.github.com/). This requires the `git-lfs` software to be installed alongside `git`. For Debian/Ubuntu systems, this can be installed using:

```shell
sudo apt install git-lfs
```

Otherwise, find the [latest release here](https://github.com/git-lfs/git-lfs/releases/latest).

### Website Generation

### Commiting Changes

## Updating the AMR Package

### Update EUCAST/CLSI Guidelines

### Update the Microbial Taxonomy

### Update the Antimicrobial Agents
