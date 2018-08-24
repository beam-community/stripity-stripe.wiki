# This part requires contributor access to the repository

- Create a new branch from the primary version branch (`master` for `2.x.x`, `1.x.x` for `1.x.x`, call it `release-x.x.x` where `x.x.x` is the new version number
- On that branch, increase version number in `mix.exs`
- List changes between this and previously released version in `CHANGELOG.md`
- Create a PR back into primary version branch
- Merge PR
- Go to the [https://github.com/code-corps/stripity_stripe/releases/new](https://github.com/code-corps/stripity_stripe/releases/new)
- Name the release `X.X.X`
- Put the same value into the tag field
- For the description, copy over the new changelog section, do not include the title with the version number
- Create the release

# This part requires hex.pm access

- From the command line, pull the latest from the primary version branch
- Run `mix hex.publish`

