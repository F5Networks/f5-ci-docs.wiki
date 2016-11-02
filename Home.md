Welcome to the f5-ci-docs wiki!

## Overview
This repository aggregates content from the individual repositories for the projects it represents (f5-marathon-lb, f5-lightweight-proxy, f5-lwp-controller, f5-k8s-controller). 

**CONTENT IN THE `docs/includes/<project>` DIRECTORIES SHOULD NEVER BE CHANGED FROM THIS REPO.** All content modifications are made in the individual project repos.

Maps can be added to this repo under `docs/`. Maps must **only** reuse content from the project directories. 

## Development:
All development takes place in feature branches in your fork of this repo. Rebase from upstream often to ensure your fork is up to date. When you're ready to submit a pull request, `rebase -i` and squash your commits together if you have more than a handful.

Once contributions have been reviewed and merged into the development branch here, they can be merged to master. 

## Branching:
Master is considered the version of record (aka, the 'stable' version). All content on this branch has been reviewed and is ready for public consumption.

## Review:
All work should be done in your fork. When you're ready to add your work to this repo, open a pull request. Assign at least one member of the team to review the PR by `@` mentioning them in your PR comment and/or assigning the PR to that person.

## Style, Voice, Tools, etc.
Consult the [F5 Open Source Documentation Style Guide](http://f5-openstack-docs.readthedocs.io/en/latest/style_guide.html) if you have any questions about voice, style, tools, etc. 
