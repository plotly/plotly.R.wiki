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

# branching and github
Timing is great -- Plotly as a team are coming up with the enforcement
of good Git/GitHub practices :)  The idea is to follow the GitHub
Flow: https://guides.github.com/introduction/flow/index.html

So let's drop the idea of a dev branch per se.  Now how can we
transition from where we are now to this new well-defined
collaborative workflow?

We need to merge branch ggplotly into master ASAP.  This entails
improving the current bar chart conversion to make use of barmode.
I'll start working on it today.

When you start working on something, create a new branch and call it
<your name>-<topic or feature>.  Keep in mind that 1 commit should be
1 thing.  And 1 branch should be 1 feature or topic.  Once we have
transitioned, we will branch off from master ($ git checkout -b <your
name>-<topic or feature> master).

For now, since ggplotly is ahead of master, you want to base your new
branch on ggplotly.  That's what I did with
https://github.com/ropensci/plotly/tree/marianne-geomstep (where I
need to add a commit with tests before I submit a pull request --
which I should not do before ggplotly is merged anyway).  But
hopefully this situation ($ git checkout -b <your name>-<topic or
feature> ggplotly) does not last, because we'll end up with merge
conflicts.

So, if possible, refrain from contributing new stuff before we merge
ggplotly into master!