# Assissted Dependency Management with Renovate

Renovate can greatly improve dependency updates. From taking over most updates on its own to assisted updates.

## Onboarding Renovate

### Prerequisites

When your repository is publishing artifacts to a registry, you should think about how dependency updates affect the versions of your packages and how renovate can deliver updates that make it to your changelog.

- For Frontend the clear recommandation to this is [release-plan](https://github.com/embroider-build/release-plan), which only requires labels to be present at your PR.

### Governance

Renovate is super helpful … when it is managed to keep renovate operable. It is required to have individuals or a team responsible to watch after renovate. They shall be set as [reviewers](https://docs.renovatebot.com/configuration-options/#reviewers) in the renovate config. In a polyglot repo this can differ amongst used programming languages.

See below what [managing renovate](#managing-renovate) involves.

### Config

Probably the hardest part of them all is to configure renovate. This will not be successful in the first place, but more likely an iterative process until a suitable config is found. Get inspiration from [learnings](./renovate-learnings.md) to construct the config or look at samples used in Clark.

## Managing Renovate

Once Renovate is onboarded, it will do many things on its own, but needs a helping hand in keeping things operational.

### Resources

Renovate only has limited resources per run (memory, execution time, disk usage) and stops whenever the first one hits its limits. Take care of these resources, so renovate can perform dep updates that are meaningful to your repo instead of wasting resources on other deps (but they happen to be higher in the queue).

| **Cause**                   | **Reason**                                                                                                            | **Treatment**                                                                                                                                                                                                        |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Updates that are not merged | Renovate still performs updating their branch and consumes resources. Prevents from reaching dep updates that matter. | - Close the PR to tell renovate to ignore that one particular dependency.<br>    <br>- Add the dependency to [ignoreDeps](https://docs.renovatebot.com/configuration-options/#ignoredeps) setting in renovate config |
| Too many branches/PRs       | Renovate can update them all with the given resources it has.                                                         | Keep the work-in-progress of renovate manageable:<br><br>- see above<br>    <br>- Help out close PRs                                                                                                                 |

### Support PRs

At times renovate needs manual support on a PR for various reasons.

#### Labels

Labels can be required for PRs to merge (eg when using [release-plan](https://github.com/embroider-build/release-plan)). Renovate is configured to assign labels to a PR, but sometimes this is failing. Your job is to add the label manually.

In case this keeps repeating, intervene and fix renovate’s config to properly assign the correct labels.

#### Automerge

Depending on your config, renovate will set PRs to automerge. This setting might be adjusted on a PR-by-PR basis, depending on the update in question, giving not all deps strictly follow semver. In other situations you want to turn automerge on, because renovate forgot it or you decide so.

#### Fix PRs

While renovate will update the deps, it will not fix the code that is using them. A manual effort is required to fix the update. Whenever you manually made a change to a PR, renovate will recognize this and stops overwriting your changes. The effort to fix a PR can vary largely.

- Little to no effort:  
    Running lint fix and push it.
- Minimum effort:  
    Change API calls to their new signature.
- Everything bigger than that:  
    Usually the dep requires more changes from a human. That can also be very tricky.

The nice thing with renovate is _assissted updates_ in these situations. Renovate preps everything and the human interaction is left to just that. No “paperwork” (aka tickets), no setup (renovate prepares the PR for you), everything is saving time here.

For minimum or little to no-effort PRs, the human interaction is measured in minutes and can be done while-you-wait-on-CI-for-another-ticket. For more effort create a post-it ticket to make your action visible on the board of your team.

You may also decide to close the PR or put the dependency on [ignoreDeps](https://docs.renovatebot.com/configuration-options/#ignoredeps).

## Caveats

Things to consider.

### No SemVer Guarantees

We use [semver](https://semver.org/) to control updates. Allowing automerge for patch and minor versions, but major version update need a review, as major versions are considered to contain breaking changes…. _in theory_. In reality this happens frequently on minor updates, too.

There are no semver guarantees, it is a loosely held suggestion. Best to counter is to have a good code coverage for this (see below).

### Success Rate Depends on Code Coverage

As CI checks verify the approval of a dependency update, success rate is coupled
to test coverage and thus expresses confidence for using renovate.

### Security Risks

Supply-chain attacks are increasing to NPM and they don't follow semver but
patch in the malicious code. There are counter-measures, such pnpm requires a
certain age for
[`minimumReleaseAge`](https://github.com/pnpm/pnpm/releases/tag/v10.16.0).

## Limitations

Things renovate can’t do:

- Update patched dependenices (add them to [ignoreDeps](https://docs.renovatebot.com/configuration-options/#ignoredeps)).
