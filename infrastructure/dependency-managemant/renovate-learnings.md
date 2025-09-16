# Renovate Learnings

- Renovate has [managers](https://docs.renovatebot.com/modules/manager/) and [datasources](https://docs.renovatebot.com/modules/datasource/)
  - We allow _managers_ per repo
  - A manager uses one to many datasources
  - Not all datasources support private registries
  - That’s tricky to configure appropriately
- After a PR from renovate is merged, all other PRs will need a rebase (bcz lock file changes) - keep that delay in mind
- Renovate will trigger the PR lint title check task (runs couple of seconds but we are charged for a minute)
- Each repo (or technology) will require maximum versions being set (eg. eslint) - we will need to figure this out
- Renovate triggers
  - Once renovate is onboarded to a new repo or a new set of versions for a bunch of packages got released, renovate will become more active then on the repo.
  - Other than that, renovate keeps rebasing PRs for non-merged updates
  - When manually requesting renovate to work:
    - Using one of the checkboxes on renovate dashboard or PRs
    - Using the mend console to start a scan
    - Schedule?

## Scheduling

Docs:

- [https://docs.renovatebot.com/key-concepts/scheduling/](https://docs.renovatebot.com/key-concepts/scheduling/)
- [https://docs.renovatebot.com/configuration-options/#schedule](https://docs.renovatebot.com/configuration-options/#schedule)

Learnings:

- Renovate by default runs every 30 minutes
- Scheduling helps to ease that or to keep renovate running during “supporting hours”
- Scheduling can be under a condition (eg. only for this datasource, or only for this dependency group)
  - That conditionals do not determine renovates expected work
- Scheduling and the amount of work are independent
- See [known limitations](https://docs.renovatebot.com/known-limitations/#timeschedule-based-limitations)

## Constraining Execution Runtime

The max execution 30 mins and it will stop wo/error message

- See: [https://docs.renovatebot.com/mend-hosted/overview/#resources-and-scheduling](https://docs.renovatebot.com/mend-hosted/overview/#resources-and-scheduling)
- Config options to control the amount of work:
  - [prHourlyLimit](https://docs.renovatebot.com/configuration-options/#prhourlylimit) - how many PRs renovate is allowed to operate on per hour
    - probably our biggest lever right now to keep renovate operational
  - [prConcurrentLimit](https://docs.renovatebot.com/configuration-options/#prconcurrentlimit) - how many PRs renovate is allowed to maintain (= open at the same time)
    - we need to keep it unlimited, as ruby PRs keep floating around and make use of that contingent
