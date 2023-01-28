Welcome to the lit-graph wiki!

This lit framework component is a simple and easy to use 2 dimensional graphing library. This component was created for the need of graphing ski resort data in my [Ski-Resort-Dashboard](https://github.com/Laughing-Man-Studios/Ski-Resort-Dashboard) project, but I figured it would be useful for anyone wanting a simple graphing component, so I decided to make it a generic and published library for anyone to use. Thanks for checking this out!

# Release Documentation
I am using the Semantic Release GitHub Action to bump the version of the project as well as add release notes for each release. More information on using Semantic Release can be found [here](https://github.com/semantic-release/semantic-release).

## Tagging Scheme
I will be using semantic versioning as the main tagging scheme. Since this is a web application and doesn't really adhere to the main criteria that [SemVer](https://semver.org/) requires, I will have somewhat of a custom versioning scheme for when to bump the different version types.

### Major Version
This is for when a major feature is implemented with breaking changes. This would mainly be a change in the API to the component, mostly the format of the date being passed in or name changes to the attributes used to pass in components

### Minor Version
This will be for when a major feature is implemented that doesn't have a breaking change. In the API case, it would be a if a new attribute was added for new types of data to be passed in, or a current attribute will accept new data.

### Patch Version
This will be bumped for run of the mill changes, whether its a bug fix or just adding minor implementation details.

## Version Bumping Implementation
To automate the bumping of versions when new changes are committed, I will be relying on the Semantic Release GitHub Action that I referenced above. This will bump the versions based on what's in the commit message of a particular commit.

### [Semantic Release Github Action](https://github.com/marketplace/actions/action-for-semantic-release)
[Here](https://github.com/semantic-release/semantic-release/blob/master/docs/usage/configuration.md#existing-version-tags) is a page for implementing semantic release within an existing project. Since Semantic Release uses git tags, I need to update my commit history with git tags as well. More documentation on that is [here](https://git-scm.com/book/en/v2/Git-Basics-Tagging).

### Commit Message
Semantic Release relies on particularly formatted commit messages in order to work. The commit message should have a header and a body. The header contains information to be used by Semantic Release and must be formatted accordingly. Below are some examples of what one would like for different version bumps.

| Commit message                                                                                                                                                                                   | Release type                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| `fix(pencil): stop graphite breaking when too much pressure applied`                                                                                                                             | ~~Patch~~ Fix Release                                                                                           |
| `feat(pencil): add 'graphiteWidth' option`                                                                                                                                                       | ~~Minor~~ Feature Release                                                                                       |
| `perf(pencil): remove graphiteWidth option`<br><br>`BREAKING CHANGE: The graphiteWidth option has been removed.`<br>`The default graphite width of 10mm is always used for performance reasons.` | ~~Major~~ Breaking Release <br /> (Note that the `BREAKING CHANGE: ` token must be in the footer of the commit) |

More information on the commit message format can be found [here](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format). The 'pencil' in the parentheses represents the scope of the change. It's optional but I am thinking of using it to help categorize commits. I believe the following categories would work well for this field:

* API - this is changes or additions to the attributes of the component
* display - any changes to the main component or sub-components around drawing the data
* Infrastructure - anything involving the build and release cycle as well as packaging