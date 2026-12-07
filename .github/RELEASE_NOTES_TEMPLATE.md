<!--
Patch record of a release. Pushing a tag vX.Y.Z (or X.Y.Z, without the v) on a commit
of main or of a vN.x maintenance branch runs .github/workflows/release-draft.yml, which
runs the tests and the build and creates the release as a draft with generated notes
and this template, with vX.Y.Z replaced by the tag.

To create the draft by hand instead:

  gh release create vX.Y.Z --draft --generate-notes --notes-file .github/RELEASE_NOTES_TEMPLATE.md

Fill in the fields below, then publish the release. Add the publish date once the
version is on npm.
-->

## Patch record

- Release tag: vX.Y.Z
- Published to npm: YYYY-MM-DD
- Components updated: list them here. A grouped Dependabot pull request shows only its group name under "Dependency updates", so copy the packages from its description.
- CVEs and advisories addressed: none
