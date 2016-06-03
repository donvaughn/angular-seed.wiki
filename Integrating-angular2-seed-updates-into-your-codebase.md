To integrate the latest updates from `angular2-seed` into your own codebase, use the following `git` commands:

Warning: Your app in src\client will be overwritten. Make a copy to replace the overwritten files after the update.

```bash
$ git remote add upstream https://github.com/mgechev/angular2-seed  // Add the `angular2-seed` repository as the `upstream` git remote
$ git pull upstream master  // combines `git fetch upstream` and `git merge upstream/master` into a single command; merges the latest commits from `angular2-seed` into your current local branch
```

After that you need to resolve the merge conflicts (if any) and you're ready to go!