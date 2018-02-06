# Welcome to the f5-ci-docs wiki!

## Overview
This repository is the home for solution documentation relating to the F5® Container Connectors. The current release branch is v2. This branch corresponds to http://clouddocs.f5.com/containers/v2/.

## Development
All development should take place in a feature branch in your fork of this repo. Rebase from upstream/master often to ensure your fork is up to date. When you're ready to submit a pull request, `rebase -i` and squash your commits together if you have more than a handful.

### Issues and Labels
All work should have a corresponding issue. Assign the "**new product feature**" label to issues relating to doc enhancements or additions for unreleased or newly-released features. 

## Branching
Master is the version of record (aka, the 'stable' version). All content on this branch has been reviewed and is ready for publication.

All bugfixes and solution doc enhancements (i.e., changes that do not introduce content for as-yet-unreleased features) should be cherry-picked to the release branch (v2) after they are merged into master. Open a pull request from the release branch in your fork to the upstream release branch. These can be self-merged once tests pass.

```
git cherry-pick -x -m 1 <commit>
git push origin/v2
```

### Content for upcoming releases

Open pull requests for content that cannot be published yet against the pre-release branch for the product. These branches will be updated from master, then merged into master & cherry-picked to the release branch when the product is released.

## Review
All work should be done in your fork. When you're ready to add your work to this repo, open a pull request into **master**. Assign at least one member of the @ContainerConnector team to review the PR by `@` mentioning them in your PR comment and/or assigning the PR to that person.

You can combine multiple small bugfixes into the same PR. Submit one commit per issue; reference the issue # in the commit message for each fix.

## Releases

When new product versions release:

- update the [releases and versioning doc](https://github.com/F5Networks/f5-ci-docs/blob/master/docs/releases_and_versioning.rst)
- merge the master branch (or cherry-pick merge commits) into the release branch (v2) to publish the new content
- create a new release from the release branch (v2) and indicate the products/versions the release pertains to in the release notes.

## Style, Voice, Tools, etc.

Consult the [F5 Open Source Documentation Style Guide](https://s3-us-west-2.amazonaws.com/staging-c2ub89n2qjgt1/docs-training/style_guide/index.html) if you have any questions about voice, style, tools, etc. 
