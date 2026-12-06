# ranbo-codez.github.io

Keeps links to the project websites working.

GitHub Pages addresses are case-sensitive and break when a repository is renamed, so
`ranbo-codez.github.io/chaipi/` would 404 now that the repository is called `ChAIpi`.
`404.html` catches any address that doesn't exist, asks the GitHub API which repository
the first folder belongs to (it matches any case and follows renames), and redirects there.
