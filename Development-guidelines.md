# Contributor's Guide

Summary: Stake an issue, branch from master, write tests, pull request, code review, +1 in the comments, merge into master..

The bottom line: [Get in the GitHub flow](https://guides.github.com/introduction/flow/index.html). And write-run-love tests :fist:.

## Stake an issue

  Let the world know what your working on. Either open an issue or tag yourself in an existing issue. 
  Not sure where to start? [Here's a great list of missing functionality](https://github.com/ropensci/plotly/issues/161).
  Tag @chriddyp and @mkor if you'd like to start a discussion!

## Work on a branch

  Name branches `<name>-<feature>` (e.g., `toby-facets`).  Keep in mind that 1 commit should be 1 thing.  
  And 1 branch should be 1 feature or topic.  Keep your local master branch up-to-date (pull frequently), 
  and branch off from master ($ git checkout -b `<name>-<feature>` master).

## Make PRs.
  
  Tag @chriddyp and @mkcor and reference the issues that your PR is solving! Include a link to the image and json diffs from the `add-r-cookbook-tests` branch. Wait until a :+1: before merging.

  Once the feature branch is properly merged, you can delete it locally:
  $ git branch -d `<name>-<feature>`
  without forcing.  To force, use -D.


## Coding style

Please follow [Google's R Style Guide](https://google-styleguide.googlecode.com/svn/trunk/Rguide.xml)
as closely as possible, excluding section 2 "Identifiers".

Notably, keep the lines to max 80 characters, and write binary operators with spaces:
```
a + b
a == b
```

Use double quotes `"`, not single quotes `'`.

## Write tests

  We have several forms of tests:

### Run-of-the-mill handmade tests of modular functionality

These are in [tests/testthat/test-*.R files](https://github.com/ropensci/plotly/tree/master/tests/testthat) which are automatically run by Travis.

### Image and JSON tests

  These tests currently live on a separate branch `add-r-cookbook-tests`.
  These tests run manually with the `save_outputs` function in the 
  [run_tests_with_outputs.R](https://github.com/ropensci/plotly/blob/add-r-cookbook-tests/run_tests_with_outputs.R)
  file. [Here is an example tests file.](https://github.com/ropensci/plotly/blob/add-r-cookbook-tests/tests/cookbook-test-suite/axes.R#L4)

  `save_outputs` takes a ggplot object `gg` and a name of the test and saves the 
  ggplot2 image, the plotly image, the plotly JSON, and the URL of the plotly graph in
  [plotly/tests/cookbook-test-suite](https://github.com/ropensci/plotly/tree/add-r-cookbook-tests/tests/cookbook-test-suite).
  
  After `run_tests_with_outputs.R` is run, you can view the changes to the JSON and the images that your tests 
  made by viewing the commit history of that branch.
  [Here is a good example.](https://github.com/ropensci/plotly/commit/ddb3b9de603c089efd8fa6e68f7c307898a415b8)
  
  Since these images live on a separate branch, you'll have to checkout that branch, copy (manually) over the tests
  that you wrote, run the tests, and push your changes up to that `add-r-cookbook-tests` branch.


### Visual test tables

Travis builds a [visual test table](http://ropensci.github.io/plotly-test-table/) for every push. Add a link to the relevant test table(s) in each PR, and check the images to avoid false negatives (tests that pass, but contain obvious visual problems). If some entries of the test table are missing, [you can restart the build](https://github.com/ropensci/plotly/pull/173#issuecomment-77234621).
  

