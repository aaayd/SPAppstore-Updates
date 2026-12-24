# SPAppstore updates

The repository SPAppstore, the app installer for the head unit, takes its own
updates from. A Store built with `aaayd/SPAppstore-Updates` in its
`update-repo.txt` looks here for a newer version and offers it with an
*Update* button.

There is nothing to add on the unit: this is not a repository of apps, and the
Store entry here is offered only as an update of the Store itself.

## For the maintainer

In SPAppstore, raise `Version` and `VersionName` in `app.conf`, then:

    python build.py release ../SPAppstore-Updates
    python tools/repo-tool.py check ../SPAppstore-Updates
    git -C ../SPAppstore-Updates add -A
    git -C ../SPAppstore-Updates commit -m "SPAppstore <version>"
    git -C ../SPAppstore-Updates push
    python tools/repo-tool.py check aaayd/SPAppstore-Updates

SPAppstore's `docs/updating.md` describes what a unit does with it.
