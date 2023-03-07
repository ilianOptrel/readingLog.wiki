# Data Science
- [x] Project Structure: [Cookiecutter](https://drivendata.github.io/cookiecutter-data-science/#cookiecutter-data-science)
   - Data is immutable
   - Notebooks are for exploration and communication
   - Analysis is a DAG
   - Build from the environment up
   - Keep secrets and configuration out of version control
   - Be conservative in changing the default folder structure
- [x] Linux Foundation: [Kedro](https://kedro.readthedocs.io/en/stable/introduction/introduction.html)
- [x] Cloudbees: [YAML](https://www.cloudbees.com/blog/yaml-tutorial-everything-you-need-get-started)
- [ ] [Twelve-Factor App](https://12factor.net/)
- [ ] [MLOps](https://ml-ops.org/)

# General topics
- [X] Stackoverflow: [Global Variables](https://stackoverflow.com/questions/59330578/how-to-avoid-using-global-variables)
   - [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
   - [SOLID](https://en.wikipedia.org/wiki/SOLID)
   - Ideally, functions are written to be pure and idempotent; that is, they don't modify global state and produce the same result when called multiple times.
   - So, no *in-place* functions where the input is modified (instead of returning a new object)
   - Single-responsibility principle: Every module, class or function in a computer program should have responsibility over a single part of that program's functionality, and it should encapsulate that part.
   - side effects: function modifies some state variable value(s) outside its local environment
      - modifying a non-local variable
      - modifying a static local variable
      - modifying a mutable argument passed by reference
      - performing I/O
      - calling other functions with side-effects
   - pure function (analogue of mathematical function)
      - no side-effects
      - identical output for identical input
   - idempotent function
   - An *in-place* algorithm is impure and non-idempotent, but if the state that it modifies is limited to its parameter(s) and its documentation and return value (usually None) support this, the behavior is predictable and comprehensible.
- Advice:
   - don't print in functions
   - don't hardcode values in functions -> makes them single-purpose

# Git Workflows:
- [x] Atlassian: [Git Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)
   - Does this workflow scale with team size?
   - Is it easy to undo mistakes and errors with this workflow?
   - Does this workflow impose any new unnecessary cognitive overhead to the team?
- [x] Atlassian: [Centralized Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
   - The central repository represents the official project, so its commit history should be treated as sacred and immutable.
   - Pushing to the central repo:
   ```
   git pull --rebase origin main
   git rebase --continue
   git rebase --abort
   git push origin main
   ```
   - Git rebase: move all of your commits to the tip of the main branch after synchronising it with the changes from the central repository
- [x] Atlassian: [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- [x] Atlassian: [Legacy: Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
   - less popular than trunk-based workflows, as it's challenging to use with CI
   - release-based workflow, good for CD
- [x] Atlassian: [Forking Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)
   - mainly for large open-source repos with untrusted 3rd-parties
- [x] Atlassian: [Trunk-based Development](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development)
   - trunk-based development is a required practice of CI/CD.
   - Best pracitces: develop in small batches, feature flags, automated testing, code reviews, < 3 active branches, merge >= 1/day, no code freezes, build fast, execute immediately
- [x] Atlassian: [Branch Types in Bitbucket](https://support.atlassian.com/bitbucket-cloud/docs/branch-a-repository/#branching_model)
   - `feature/`, `release/`, `bugfix/`, `hotfix/`
- [ ] Martin Fowler: [Patterns for Managing Source Code Branches](https://martinfowler.com/articles/branching-patterns.html)
- [ ] Atlassian: [Feature Flags](https://www.atlassian.com/continuous-delivery/principles/feature-flags)

## Feature branches vs. CI
- [ ] Steemit: [Feature Branches vs CI](https://steemit.com/programming/@dez1337/git-feature-branches-vs-continuous-integration-ci-improve-your-software-development)
- [ ] Jillesvangurp: [Using feature branches effectively](https://www.jillesvangurp.com/blog/2011-07-16-using-git-and-feature-branches-effectively.html)

## DevOps
- [x] Martin Fowler: [DevOpsCUlture](https://martinfowler.com/bliki/DevOpsCulture.html)
   - DevOps culture blurs the line between the roles of developer and operations staff and may eventually eliminate the distinction. One common anti-pattern when introducing DevOps to an organization is to assign someone the role of 'DevOps' or to [call a team a 'DevOps team'](http://www.thoughtworks.com/radar/techniques/separate-devops-team).
   - building quality into the development process: CD, Self-testing Code
   - feedback: Production monitoring
   - Automation: Testing, configuration, deployment
- [ ] GitHub: [What is DevOps?](https://resources.github.com/devops/)
- [x] GitHub: [DevOps Fundamentals part 1](https://github.blog/2020-10-07-devops-definition/)
   - While it’s tempting to immediately adopt a specific set of DevOps tools or a prescribed toolchain to try to shortcut your DevOps journey, choosing the right tooling for your organization is key to your success.
   - Key concepts: Shared Ownership (no Silos), Workflow Automation (no institutional knowledge), Rapid Feedback (automated reporting and testing)
- [ ] GitHub: [DevOps Fundamentals part 2](https://github.blog/2020-10-29-getting-started-with-devops-automation/)
- [ ] GitHub: [DevOps Fundamentals part 3](https://github.blog/2020-12-03-the-evolving-role-of-operations-in-devops/)
- [ ] GitHub: [Seven DevOps tips for faster App development](https://assets.ctfassets.net/wfutmusr1t3h/5cyb9QdPBHFKcA5INPodB5/3cfd11c247a87f4bf62ad03d1e3dc007/_downloads_GitHub-Top-7-tips-for-faster-application-development-with-DevOps.pdf)
- [ ] Microsoft Azure: [Was ist DevOps?](https://azure.microsoft.com/de-de/resources/cloud-computing-dictionary/what-is-devops/)
- [ ] Atlassian: [DevOps Best Practices](https://www.atlassian.com/devops/what-is-devops/devops-best-practices)

## CI/CD
- [x] Martin Fowler: [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
- [ ] RealPython: [CI](https://realpython.com/python-continuous-integration/)
- [ ] Github: [CI/DC](https://resources.github.com/ci-cd/)
- [ ] Martin Fowler: [Software Delivery Guide](https://martinfowler.com/delivery.html)
- [ ] Atlassian: [Continuous Delivery](https://www.atlassian.com/continuous-delivery)

# Testing
- [ ] James Shore: [TDD](http://www.jamesshore.com/v2/projects/lunch-and-learn)
- [x] James Shore: [Red-Green-Refactor](http://www.jamesshore.com/v2/blog/2005/red-green-refactor)
- [x] Martin Fowler: [Testing Vocabulary](https://martinfowler.com/bliki/TestDouble.html)
- [ ] Martin Fowler: [Mocks aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html)
- [x] RealPython: [Testing](https://realpython.com/python-testing/)
- [ ] RealPython: [CLI Testing](https://realpython.com/python-cli-testing/)
- [ ] RealPython: [Doctest](https://realpython.com/python-doctest/)
- [x] Michael Feathers: [Unit testing rules](https://www.artima.com/weblogs/viewpost.jsp?thread=126923)
- [ ] Atlassian: [Automated Testing](https://www.atlassian.com/devops/devops-tools/test-automation)
- [ ] Atlassian: [Types of Software Testing](https://www.atlassian.com/continuous-delivery/software-testing/types-of-software-testing)

# Agile
- [ ] Atlassian: [What is agile?](https://www.atlassian.com/agile)