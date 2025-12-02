# Issues

Always start by adding an issue before putting a lot of effort into making a pull request. The core developer team will consider if and how the fix or functionality should be implemented in the repository. Sometimes, the functionality may be outside of what the community in general expects of the application. Sometimes, the functionality should be developed as a plugin, in its own repository.

Use the provided issue template and make an effort to provide a clear and detailed description. Providing screenshots, animations and other supporting materials can do wonders to convey a complex concept.

# Pull requests

Follow the instructions provided here: [DEVELOPING](https://github.com/origo-map/origo/blob/master/DEVELOPING.md)

All new features or changes to existing functionality should be clearly documented in the [origo-documentation](https://github.com/origo-map/origo-documentation) repository. It is the PR author's responsibility to also publish a PR updating the relevant sections of the documentation.

# Tags

When managing incoming issues and pull requests, the core developer team uses some of the available tags to keep track of to-dos and how to treat suggestions.

All issues should be tagged exactly one of the following tags:

* Issues
  * PR accepted - Anyone can write a PR for this issue
    * _The core developer team considers this issue a useful contribution, but will not take responsibility to fix the issue or implement the suggestion. There may be a discussion about how the functionality/change should be implemented, but its general purpose is welcomed._
  * core - May be fixed by a core developer
    * _The core developer team considers this issue to be within the scope of their responsibility. This does not guarantee that it will be fixed within any known time frame._
  * bug - May be fixed by a core developer
    * _Handled the same as the issues tagged with `core`, but for problems where new functionality doesn't work as intended or regressions of existing funcionality._
  * dependencies - Pull requests or issues for updating a dependency file
    *  _Handled the same as the issues tagged with `core` and `bug`, but purely for maintenance of dependencies._

The developer team considers it within the scope of their responsibility to review and test submitted PRs only if they have an open and connected issue with one of the above tags. The following set of labels are used for the PRs:

* Pull Requests
  * dependencies - Pull requests or issues for updating a dependency file
    * _See above._
  * PR approved - To highlight approved PR:s as it is not shown in list which are approved.
    * _Applied when a core developer has tested and approved the PR for merging. Usually the PR is then merged by another core developer, which may or may not be the author._
  * Awaiting documentation - Docs needs to be provided before approval
    * _PRs are tagged with `Awaiting documentation` and will not be merged until documentation is provided and this tag is removed, even if the PR itself is OK as it is._

# Assignment

* Issues
  * _Core developers assign themselves to issues if/when they plan to start working on a PR._
* Pull Requests
  * _Core developers assign themselves to PRs to indicate that they plan to test/review the PR._

# Release Instructions