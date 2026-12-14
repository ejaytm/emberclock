# Security policy

## Reporting a vulnerability

Please don't open a public issue for a security problem. Report it privately through
GitHub's **Security → Report a vulnerability** form on this repository, with the steps to
reproduce it, the Emberclock version you saw it on, and the commit or the date you installed or
last updated it: an install made between releases can hold commits newer than its version.

You can expect a first reply within a week. Fixes ship in a new release; marketplace installs
pick it up on their next update.

## Scope

Emberclock runs inside Claude Code as a plugin: its hooks read Claude Code's own usage and
session state and draw a band, pane and toasts. It makes no network requests and stores no
credentials. Reports about how it handles that local state, or about this repository's
GitHub workflow, are in scope.
