The developers follow the following versioning scheme:

major.minor.patch-[alpha|beta|rc].build

We use the following [semantic versioning policy](http://semver.org/):

    major           - version when you make incompatible API changes.
    minor           - when you add functionality in a backwards-compatible manner.
    patch           - when you make backwards-compatible bug fixes.
    alpha|beta|rc   - pre-release extensions
    build           - increments on each build.

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format (alpha, beta, rc).

_Build metadata SHOULD be ignored when determining version precedence._

Check the [ReleaseNotes.md](https://github.com/RadicalFx/radical/blob/develop/ReleaseNotes.md) for the version history of all the Radical's packages.