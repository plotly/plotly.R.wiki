# Contributing

Summary: Branch from master, pull request, code review, +1 in the comments, merge into master.

The idea is to follow the GitHub
Flow: https://guides.github.com/introduction/flow/index.html

When you start working on something, create a new branch and call it
`<name>-<feature>` (e.g., `toby-facets`).  Keep in mind that 1 commit should be
1 thing.  And 1 branch should be 1 feature or topic.  Keep your local
master branch up-to-date (pull frequently), and branch off from master
($ git checkout -b `<name>-<feature>` master).

Submit a PR (pull request) and ask somebody else to review your code.

Once the feature branch is properly merged, you can delete it locally:
$ git branch -d `<name>-<feature>`
without forcing.  To force, use -D.


# Coding style

Please follow [Google's R Style Guide](https://google-styleguide.googlecode.com/svn/trunk/Rguide.xml)
as closely as possible, excluding section 2 "Identifiers".

Notably, keep the lines to max 80 characters, and write binary operators with spaces:
```
a + b
a == b
```

Use double quotes `"`, not single quotes `'`.

Emacs/ESS is for dinosaurs...