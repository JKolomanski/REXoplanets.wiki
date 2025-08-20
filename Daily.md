Daily diary for keeping the notes for the internship. Please copy the [template](https://github.com/JKolomanski/Praktyki/wiki/Daily-(template)).

<details>
<summary>Day 1</summary>

## Day 1 (2025-07-21)
### 🏁 Done
- Set up project workflow
- Initialized R package
- Added templated for pull requests
- Added issue templates

### 🚩 Issues
- None

### 🎓 Learned
- New Github feature unlocked: Projects 
- Introduced to SCRUM, story points and MoSCoW
- Git commands: checkout and branch

### ⏭️ Next
- Start actual development
- Read assigned learning materials
- Read about Agile and Waterfall - what are the differences?
- Read about `roxygen2` tags.
- Read about [tidyverse style guide](https://style.tidyverse.org/)
- Thing about other types of example data, play around with sample exports.
- Brainstorming regarding data transformation and interesting statistics to calculate.

</details>
<details>
<summary>Day 2</summary>

## Day 2 (2025-07-22)
### 🏁 Done
- Read assigned materials
- Added sample data to the package
- Added roxygen2 to the package
- Added a function that returns the amount of appearances of each star in a given dataset and fixed some bugs in it

### 🚩 Issues
- Not knowing how to handle version numbering when there are multiple PR's starting from the same version number
- Not knowing the dataset and api well enough

### 🎓 Learned
- Writing functions in R:
- writing docstrings
- implementing them in a package
- Some basic info about packages: roxygen2, devtools, usethis
- functions:
- `devtools::load_all()`
- `rogyxen2::roxygenise()`
- `dplyr::mutate(), summarise(), n()`

### ⏭️ Next
- Find and read `lintr` documentation
- Read `testthat` documentation.
- Pick up tasks from the board.
- Brainstorming regarding data transformation and interesting statistics to calculate.

</details>
<details>
<summary>Day 3</summary>

## Day 3 (2025-07-24)
### 🏁 Done
- Gathered new example data.
- Fixed: `dplyr` missing from description file.
- Fixed: `summarize_star_occurances` throws `dplyr` error if invalid `data_frame` is passed.
- Started work on ESI function.
- Deep research and brainstorming about package analytical capabilities.

### 🚩 Issues
- lintr sometimes throws `! Malformed config file, ensure it ends in a newline
  Malformed config setting 'linters'
  unused argument (operator = "=")` error, seemingly randomly

### 🎓 Learned
- Agile, waterfall and differences between them
- Basics of writing and running unit tests in R with testthat
- rogyxen2 uses docstrings to build NAMESPACE file
- ESI and stellar flux calculations

### ⏭️ Next
- Add all ideas to the board
- Finish work on ESI function
- Pick up next tasks from the board

</details>
<details>
<summary>Day 4</summary>

## Day 4 (2025-07-26)
### 🏁 Done
- Worked on ESI and Stellar Flux functions
- Started work on adding a constant with API link
- Fixed `DESCRIPTION` file being malformed

### 🚩 Issues
- Difficulties with data transformation in ESI and Stellar Flux functions

### 🎓 Learned
- Gained more practical experience with writing R code

### ⏭️ Next
- Refactor ESI and Stellar Flux functions to take in singular values
- Pick up tasks from the board

</details>
<details>
<summary>Day 5</summary>

## Day 5 (2025-07-27/28)
### 🏁 Done
- Finished adding constant with API link
- Research on planet classification systems
- Started work on function to classify planets
- Continued work on `calculate_esi()` and `calculate_solar_flux()`

### 🚩 Issues
- Changed concept on `calculate_esi` input data format midway through development, adding on time.

### 🎓 Learned
- Gained further experience with writing R functions and unit tests
- Checkmate package

### ⏭️ Next
- Update missing information in the `DESCRIPTION` file.
- Read `checkmate` documentation and apply `checkmate` to assert input validity in the package.
- Start working on API calls and functions that interface with the TAP API.
- Read assigned reading materials.

</details>
<details>
<summary>Day 6</summary>

## Day 6 (2025-07-29)
### 🏁 Done
- Finished work on ESI function
- Added package description and authors information to the `DESCRIPTION` file.
- Started implementing `checkmate to the package`.
- Added missing `@examples` tags to docstrings in functions


### 🚩 Issues
- Exoplanets archive is experiencing a temporary interruption.
- Lintr not working properly (can't setup on new computer).

### 🎓 Learned
- Using `checkmate` package for easier input checking
- `DESCRIPTION` file in R package development

### ⏭️ Next
- Reading materials
- (if possible) start working on function for sending API requests
- Extend already available functionalities
- Start brainstorming about the Shiny app
- Add CI to the project


</details>
<details>
<summary>Day 7</summary>

## Day 7 (2025-07-30 - 025-08-01)
### 🏁 Done
- Finished work on function for classyfying planets.
- Finished work on implementing input validation using `checkmate`.
- Started working on data visualisation.
- Added missing examples in documentation for most functions.
- Started working on function to fetch tables from API

### 🚩 Issues
- Exoplanets archive is experiencing a temporary interruption.
- `testthat` `expect...()` functions take in regex string which causes the error message to be interpreted wrong
- Issues with plotting resulst of `calculate_esi` with ggplot2
- Issues with handling caching and redirects with `httr2`
- `read_csv` assigning wrong columns types for some fetched data from `ps` table

### 🎓 Learned
- http, http methods and http status codes
- basics of `httr2` package
- `tryCatch` function

### ⏭️ Next
- More code
- Finish table fetching function
- Finish basic visualization function
- Add column name label index
- Add visualizations of star systems
- Add unit tests for fetching function (@m-kolomanski)
- Add boilerplate / template for Shiny application (@m-kolomanski)

</details>
<details>
<summary>Day 8</summary>

## Day 8 (2025-08-02 - 025-08-03)
### 🏁 Done
- Finished table fetching function
- Added function to generate scatterplot for ESI
- Worked on function to visualize star systems

### 🚩 Issues
- R command check viewing colum names in ggplot as functions, throwing an error

### 🎓 Learned
- Git rebase
- A lot about ggplot, scatterplots, colors in ggplot
- Modules in shiny apps exist and how they communicate with each other
- How to test api calls

### ⏭️ Next
- Work out nice column name labels
- Update `fetch_table` with different file formats
- Better error messages for `fetch_table`
- Sketch out first module with star system visualization

</details>
<details>
<summary>Day 9</summary>

## Day 9 (2025-08-04 - 025-08-05)
### 🏁 Done
- Finished function for visualizing star systems
- Added the option to choose prettier table column names in fetch_table
- Read and watched assigned materials

### 🚩 Issues
- Column mapping provided by API authors had columns with duplicate labels

### 🎓 Learned
- Types of tests
- `dplyr::rename()`
- Shiny app modules

### ⏭️ Next
- @m-kolomanski:
  - create boilerplate module for Star systems page
  - create search module
- @JKolomanski
  - refresh module on shiny
  - work on managing multiple output formats in `fetch_table`
  - better response handling for `fetch_table`
  - research more calculations
  - implement more methods for classifying planets and stars
  - play around with logo

</details>
<details>
<summary>Day 10</summary>

## Day 10 (2025-08-06 - 2025-08-07)
### 🏁 Done
- Finished working on adding readable column names.
- Added function to calculate star's habitable zone
- Added the ability to choose output format in `fetch_table`

### 🚩 Issues
- `plot_star_system` used unimported functions in examples which caused all R cmd checks to fail.
- Issues with installing packaged via `pak` on Fedora.

### 🎓 Learned
- Basics of structuring apps with `bslib`
- Named lists in R

### ⏭️ Next
- Add proper `README` to the project
- Imrove `fetch_table` to better handle different html `responses`
- Improve `calculate_esi` to allow for more specific calculations
- Add habitable zone visualization to `plot_star_system`


</details>
<details>
<summary>Day 11</summary>

## Day 11 (2025-08-08)
### 🏁 Done
- Added proper README
- Extended `calculate_esi` for more flexibility


### 🚩 Issues
- Having to reinstall many dependencies (possibly of system updates)

### 🎓 Learned
- Writing README files and markdown in general

### ⏭️ Next
- Finish README
- Refactor new improvements to `calculate_esi`
- Add habitable zone visualization to `plot_star_system`
- Add better response handling for non-200 responses in `fetch_table`

</details>
<details>
<summary>Day 12</summary>

## Day 12 (2025-08-09 - 2025-08-11)
### 🏁 Done
- Designed logo
- Finished work on README
- Experimented with refactors for `calculate_esi`
- started work on habitable zone visualization


### 🚩 Issues
- R command check seing `REXoplanets.Rproj` as an improper file

### 🎓 Learned


### ⏭️ Next
- finish changes to `calculate_esi`
- add habitable zone visualization
- add better status code handling for `fetch_table`

</details>
<details>
<summary>Day 13</summary>

## Day 13 (2025-08-12 - 2025-08-13)
### 🏁 Done
- Finished `calculate_esi` changes.
- Added habitable zone visualization.
- Started work on better status code handling for `fetch_table`.
- Started work on module for mapping star systems.

### 🚩 Issues
- API servers are sometimes experiencing issues.
- Issues with making ggplot2 fully occupy a bslib::card

### 🎓 Learned
- writing Shiny modules in practice:
   - writing ui functions
   - writing server functions
   - reactive variables

### ⏭️ Next
- Finish better status code handling for `fetch_table`
- Finish applications

</details>
<details>
<summary>Day 14</summary>

## Day 14 (2025-08-13 - 2025-08-17)
### 🏁 Done
- Finished work on better status code handling for `fetch_table`.
- Added module for star system visualization
- Added optional legend for plotting systems
- Added module for viewing planet information
- Added module for viewing star information

### 🚩 Issues
- Using `Reactable` wasn't the best choice for our data presentation needs.

### 🎓 Learned
- Using Reactable
- Creating responsive layouts
- Using `bslib` for theming and layouts
- integrating css with Shiny and `bslib`

### ⏭️ Next
- Improve visuals for legend
- Improve data presentation in the app


</details>
<details>
<summary>Day 15</summary>

## Day 15 (2025-08-18)
### 🏁 Done
- Finished work on all modules

### 🚩 Issues
- Struggling to achieve desired responsive grid layout 

### 🎓 Learned
- Using `bslib` value boxes
- pkgdown

### ⏭️ Next
- Get package ready for release
- Submit to CRAN

</details>
<details>
<summary>Day 16</summary>

## Day 16 [FINAL] (2025-08-19)
### 🏁 Done
- Merged `feature` branches with `main`
- Got package ready for CRAN submission
- Submitted package to CRAN

### 🚩 Issues
- Automated checks take a long time, cashing will be required to speed up the process

### 🎓 Learned
- Resolving more complex merge conflicts in git
- CRAN submission process
