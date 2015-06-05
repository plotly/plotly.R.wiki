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
  
  Before you [create a pull request](https://help.github.com/articles/creating-a-pull-request/) with your contribution, please write a test to verify that it works, and make sure `devtools::check()` runs locally without error. Every time you push to GitHub, [TravisCI](https://travis-ci.org/) will automagically run tests and create a [visual test table](http://ropensci.github.io/plotly-test-table/). 

After creating the pull request, wait until a :+1: before merging. Once the branch is merged, you can delete it locally:

  $ git branch -d `<name>-<feature>`
  without forcing.  To force, use -D.