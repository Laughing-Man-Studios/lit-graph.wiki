Welcome to the lit-graph wiki!

This lit framework component is a simple and easy to use 2 dimensional graphing library. Thanks for checking this out!

# Release Documentation
I am using the Semantic Release GitHub Action to bump the version of the project as well as add release notes for each release. More information on using Semantic Release can be found [here](https://github.com/semantic-release/semantic-release).

## Tagging Scheme
I will be using semantic versioning as the main tagging scheme. Since this is a web application and doesn't really adhere to the main criteria that [SemVer](https://semver.org/) requires, I will have somewhat of a custom versioning scheme for when to bump the different version types.

Major Version
This is for when a major feature is implemented with breaking changes. This would mainly be a change in the API to the component, mostly the format of the date being passed in or name changes to the attributes used to pass in components

Minor Version
This will be for when a major feature is implemented that doesn't have a breaking change. In the API case, it would be a if a new attribute was added for new types of data to be passed in, or a current attribute will accept new data.

Patch Version
This will be bumped for run of the mill changes, whether its a bug fix or just adding minor implementation details.

| Commit message                                                                                                                                                                                   | Release type                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| `fix(pencil): stop graphite breaking when too much pressure applied`                                                                                                                             | ~~Patch~~ Fix Release                                                                                           |
| `feat(pencil): add 'graphiteWidth' option`                                                                                                                                                       | ~~Minor~~ Feature Release                                                                                       |
| `perf(pencil): remove graphiteWidth option`<br><br>`BREAKING CHANGE: The graphiteWidth option has been removed.`<br>`The default graphite width of 10mm is always used for performance reasons.` | ~~Major~~ Breaking Release <br /> (Note that the `BREAKING CHANGE: ` token must be in the footer of the commit) |