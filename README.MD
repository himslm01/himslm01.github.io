# How to use this repository

This repository is the source for <https://himslm01.github.io/>.

This repository is a Visual Studio Code devcontainer. Use the "Remote-Containers: Reopen in Container" command in VSCode.

## Changing Gems

If Gems are added to Gemfile, run this to download and install them. 

```console
bundle install
```

The same command is run when the devcontainer is rebuilt, so that's also an option.

## Rebuild site with Jekyll

This command builds the site from the `docs` folder into the `_site` folder, which is ignored by git.

```console
bundle exec jekyll build --source docs
```

* `--source docs` the folder where the Jekyll site is.

## Serve site with Jekyll

This command builds the site from the `docs` folder into the `_site` folder and serves the site on port 4000 of a simple webserver. 

```console
bundle exec jekyll serve --source docs --livereload --force_polling --unpublished
```

* `--source docs` the folder where the Jekyll site is.
* `--livereload` refreshes your browser automatically when you edit files.
* `--force_polling` helps file watching work reliably across container bind mounts.
* `--unpublished` to preview unpublished pages.
