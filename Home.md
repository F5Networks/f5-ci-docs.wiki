Welcome to the f5-ci-docs wiki!

## Overview
This repository is the home for solution documentation relating to the F5® Container Integrations. Content on the `v1` branch corresponds to content in http://clouddocs.f5.com/containers/v1/.

## Development:
All development should take place in a feature branch in your fork of this repo. Rebase from upstream/master often to ensure your fork is up to date. When you're ready to submit a pull request, `rebase -i` and squash your commits together if you have more than a handful.

Once contributions have been reviewed and merged into the master branch here, merge commits will be cherry-picked to the v1 branch using `git cherry-pick -m 1`. 

## Branching:
Master is considered the version of record (aka, the 'stable' version). All content on this branch has been reviewed and is ready for public consumption.

## Review:
All work should be done in your fork. When you're ready to add your work to this repo, open a pull request. Assign at least one member of the team to review the PR by `@` mentioning them in your PR comment and/or assigning the PR to that person.

## Style, Voice, Tools, etc.

NOTE: updated link to the style guide coming soon
Consult the [F5 Open Source Documentation Style Guide](http://f5-openstack-docs.readthedocs.io/en/latest/style_guide.html) if you have any questions about voice, style, tools, etc. 
