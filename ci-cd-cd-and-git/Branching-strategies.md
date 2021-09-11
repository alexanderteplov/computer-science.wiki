# Branching strategies (workflows)

## Trunk/Mainline based flow / Release Flow / One Flow

Branch is created for a release, but only release engineers commit to the release branches. They may also cherry-pick individual commits from the mainline to the release branch if there is a desire to do so, for example in case of a bugfix. This branching model requires a lot of discipline, because a faulty commit almost instantly affects other developers. To maintain the mainline in a constantly healthy state, automatic pre-commit verifications and code reviews are frequently used. The state of the mainline codebase is generally monitored by a dedicated machine.

<img src="ci-cd-cd-and-git/images/TrunkBased_flow.png" width="600px" />

## Feature Branch Workflow

The core idea behind the Feature Branch Workflow is that all feature development should take place in a dedicated branch instead of the main branch. This encapsulation makes it easy for multiple developers to work on a particular feature without disturbing the main codebase.

The Git Feature Branch Workflow is a composable workflow that can be leveraged by other high-level Git workflows.

<img src="ci-cd-cd-and-git/images/FeatureBranch_flow.svg" width="400px" />

## Git Flow

 It assigns very specific roles to different branches and defines how and when they should interact. In addition to feature branches, it uses individual branches for preparing, maintaining, and recording releases.

 It contains Feature Branch flow.

<img src="ci-cd-cd-and-git/images/Git_flow.svg" width="400px" />

## GitHub flow

In reaction to Git flow a simpler alternative was detailed, called GitHub flow. This flow has only feature branches and a master branch. Anything in the master branch is deployable, so to work on something new, create a descriptively named branch. When it's ready, you create a merge or pull request. After someone else has reviewed and signed off on the feature, it **deployed**, got feedback, and merged into master.

 It contains Feature Branch flow.

<img src="ci-cd-cd-and-git/images/GitHub_flow.svg" width="400px" />

## GitLab flow

The GitLab flow suggests creating environment branches like staging and production. When someone wants to deploy to staging they create a merge request from the master branch to the pre-production branch. And going live with code happens by merging the staging branch into the production branch. This workflow, where commits only flow downstream, ensures that everything has been tested on all environments.

<img src="ci-cd-cd-and-git/images/GitLab_flow.svg" width="400px" />

## Forking Workflow

The Forking Workflow is fundamentally different than other popular Git workflows. Instead of using a single server-side repository to act as the “central” codebase, it gives every developer their own server-side repository. The Forking Workflow is most often seen in public open source projects.

1. A developer 'forks' an 'official' server-side repository. This creates their own server-side copy.
2. The new server-side copy is cloned to their local system.
3. A Git remote path for the 'official' repository is added to the local clone.
4. A new local feature branch is created.
5. The developer makes changes on the new branch.
6. New commits are created for the changes.
7. The branch gets pushed to the developer's own server-side copy.
8. The developer opens a pull request from the new branch to the 'official' repository.
9. The pull request gets approved for merge and is merged into the original server-side repository

## *Links*

- [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow#:~:text=The%20overall%20flow%20of%20Gitflow,branch%20is%20created%20from%20master&text=When%20a%20feature%20is%20complete%20it%20is%20merged%20into%20the,branch%20is%20created%20from%20master)
- [Understanding the GitHub flow](https://guides.github.com/introduction/flow/)
- [Forking Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)
- [Release and Branching Strategies (Epam)](https://elearn.epam.com/courses/course-v1:EPAM+EngXBootcamp+2020/courseware/1449ddea075b425080ae24a5fc970477/a2e2914d134b424196582858f7726d04/3?activate_block_id=block-v1%3AEPAM%2BEngXBootcamp%2B2020%2Btype%40vertical%2Bblock%401c979824cfed42cb8324663170c4fde3)
