# RapidDoc

This is a project the visualizes the `openapi.json` file into a webpage the user can navigate and
use for searching though the API documentation.

Repo: https://github.com/rapi-doc/RapiDoc
Webpage: https://rapidocui.com/

## How to update
RapiDoc is published to npm as the `rapidoc` package. Copy the following file of the version you
want, from `dist/` of the package (`npm pack rapidoc@<version>`), or from
`https://unpkg.com/rapidoc@<version>/dist/rapidoc-min.js`:
 - rapidoc-min.js

The repository's releases page also lists releases of other RapiDoc packages, so its latest
release is not necessarily `rapidoc`.

The file `index.html` is custom for `rocket-okapi` and thus should not be replaced.

The `index.html` and `rocket-okapi/src/rapidoc.rs` should be update to support new tags added.
It should thus be compared with the attribute reference: https://rapidocui.com/docs/rapidoc/reference/
Attributes that a newer version no longer has are listed, with what replaces them, on
https://rapidocui.com/docs/rapidoc/migration/removed-attributes/

Make sure you also document the update in the changelog.
