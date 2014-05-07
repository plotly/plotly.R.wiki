# branching and github

The idea is to follow the GitHub
Flow: https://guides.github.com/introduction/flow/index.html


When you start working on something, create a new branch and call it
name-feature e.g. toby-ggplotly-facets or scott-ggplotly-iframes.  Keep in mind that 1 commit should be
1 thing.  And 1 branch should be 1 feature or topic.  Once we have
transitioned, we will branch off from master ($ git checkout -b name-feature master).


Now make sure your master branch is always up-to-date and create new
branches based on master.
Create one branch for one feature (or even less than one feature).
And call the branch with that convention I suggested earlier, so we
know the +1 should come from someone else, and the merge should be
done by the author.

Once the feature branch is properly merged, you can delete it locally:
$ git branch -d name-feature
Without forcing.  To force, use -D.

# coding style
I mostly just follow the defaults from emacs/ess -- I have the following line in my .emacs file
```
(setq ess-default-style 'DEFAULT)
```
Also please keep the lines to max 80 characters, and write binary operators with spaces:
```
a + b
a == b
```
