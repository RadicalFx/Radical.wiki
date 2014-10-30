In Radical we follow a set of rules to prepare and publish a new release:

* Define the milestone
* Define an issue for everything that gets touched
* Associate the issue to the milestone
* Use [GitFlow](http://scottchacon.com/2011/08/31/github-flow.html) to commit changes
* Associate a commit with an issue and close it
* Publish the release associated to the milestone

This routines allows us to be able to auto-generate [release notes](https://github.com/RadicalFx/radical/blob/develop/ReleaseNotes.md), trying to be compatible with the [Semantic Release Notes](http://www.semanticreleasenotes.org/) using a [release notes compiler](https://github.com/Particular/GitHubReleaseNotes).