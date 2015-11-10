# Contributor's Guide

Summary: Stake an issue, branch from master, write tests, pull request, code review, +1 in the comments, merge into master..

The bottom line: [Get in the GitHub flow](https://guides.github.com/introduction/flow/index.html). And write-run-love tests :fist:.

## Stake an issue

  Let the world know what your working on. Either open an issue or tag yourself in an existing issue. 
  Not sure where to start? [Here's a great list of missing functionality](https://github.com/ropensci/plotly/issues/161).
  Tag @chriddyp, @cpsievert, and/or @13bzhang if you'd like to start a discussion!

## Work on a branch

  Name branches `<name>-<feature>` (e.g., `toby-facets`).  Keep in mind that 1 commit should be 1 thing.  
  And 1 branch should be 1 feature or topic.  Keep your local master branch up-to-date (pull frequently), 
  and branch off from master ($ git checkout -b `<name>-<feature>` master).

## Coding style

  Please follow [Hadley's Style Guide](http://adv-r.had.co.nz/Style.html) as closely as possible.

## Make PRs.
  
  Before you [create a pull request](https://help.github.com/articles/creating-a-pull-request/) with your contribution, it's a good idea to verify that tests pass on your machine. To run tests, first make sure your working directory is under __plotly__'s R package source.

```r
getwd()
#> [1] "/path/to/plotly"
```

Then do:

```r
# the pull request number is arbitrary when running locally
Sys.setenv('TRAVIS_PULL_REQUEST' = '1')
Sys.setenv('TRAVIS_COMMIT' = substr(system('git rev-parse HEAD', intern = T), 1, 7))
devtools::load_all(); source('tests/testthat.R', chdir = TRUE)
```


This will roughly simulate what [TravisCI](https://travis-ci.org/) will run when you create a pull request. You can also build a plotly/ggplot2 comparison table by doing:

```r
Sys.setenv('PLOTLY_TEST' = 'TRUE')
devtools::load_all(); source('tests/testthat.R', chdir = TRUE)
```

After creating the pull request, wait for a :+1: before merging.