GitLab is developed by a small core team of developers who like to spend their time making GitLab a better product for you. If you open a new issue in the issue tracker, please be patient as we may not be able to respond to it immediately. But don't worry, we read them all and we will work hard to get in touch with you or to fix them as soon as possible.

## Ruling out common errors

Some errors are common and it may so happen, that you are not the only one who stumbled over a particular issue. We have [collected several of those and documented quick solutions](https://github.com/gitlabhq/gitlab-public-wiki/wiki/Trouble-Shooting-Guide) for them.

## First aid

Please visit our [Support Forum](https://groups.google.com/forum/#!forum/gitlabhq) for any kind of question regarding the usage or adiministration/configuration of GitLab.

### Use the support forum if ...

* You get permission denied errors
* You can't see your repos
* You have issues cloning, pulling or pushing
* You have issues with web_hooks not firing

**Search** for similar issues before posting your own, there's a good chance somebody else had the same issue you have now and had it resolved.

## Feature suggestions

Feature suggestions don't belong in issues but can go to [Feedback forum](http://gitlab.uservoice.com/forums/176466-general) where they can be voted on.

## Paid support

Community support in the [Support Forum](https://groups.google.com/forum/#!forum/gitlabhq) is done by volunteers. Paid support is available from [GitLab.com](http://blog.gitlab.com/services/)

## Pull requests

Code speaks louder than words. If you can please submit a pull request with the fix including tests.

## The extra mile

### Use GitHub's issue tracker if ...

* For obvious bugs or misbehavior in GitLab in the master branch. Please include the revision id and a reproducible test case.
* For problematic or insufficient documentation. Please include a suggestion to improve it.

If you're unsure where to post, post it to the [Support Forum](https://groups.google.com/forum/#!forum/gitlabhq) first.
There are a lot of helpful GitLab users there who may be able to help you quickly.
If your particular issue turns out to be a bug, it will find its way from there to the [issue tracker on GitHub](https://github.com/gitlabhq/gitlabhq/issues).


## When submitting an issue or suggestion

**Search** for similar entries before submitting your own, there's a good chance somebody else had the same issue or idea. Show your support with `:+1:` and/or join the discussion.

Please consider the following points when submitting an **issue**:

* Summarize your issue in one sentence (what happened wrong, when you did/expected something else)
* Describe your issue in detail (including steps to reproduce)
* Add logs or screen shots when possible
* Describe your setup (use relevant parts from `sudo -u gitlab -H bundle exec rake gitlab:env:info`)

Please consider the following points when submitting a feature **suggestion**:

* Summarize your suggestion in one sentence
* Describe your idea (intent, use cases, benefits, caveats, mock ups, etc.)
* Where appropriate, provide comparisons to other solutions
* Can it be broken down into smaller parts?
* Would you be willing to implement it?

## Thank you!

By taking the time to ask your question in the right place, you help the development team to organize and prioritize issues and suggestions in order to make GitLab a better product for us all.