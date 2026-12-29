# Yecheol Kim's Website

## Local preview and publishing

Edit the site content, then build locally with the GitHub Pages Jekyll image from the repository root:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/workspace" \
  -e GITHUB_WORKSPACE=/workspace \
  -e INPUT_SOURCE=. \
  -e INPUT_DESTINATION=_site \
  -e GITHUB_REPOSITORY=rasd3/rasd3.github.io \
  -e GITHUB_API_URL=https://api.github.com \
  ghcr.io/actions/jekyll-build-pages:v1.0.13
```

Serve the generated website locally:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory _site
```

Review the changes at http://127.0.0.1:8000/ before committing and publishing to the `master` branch. GitHub Pages builds and publishes the website automatically after the branch is updated.

## External Libraries
- Framework: [Jekyll](http://jekyllrb.com/)
- CSS
  - [Skeleton](getskeleton.com)
  - Tabs: [Skeleton Tabs](https://github.com/nathancahill/skeleton-tabs)
  - Experience: [Timeline](https://codepen.io/NilsWe/pen/FemfK)
  - Icons: [Font Awesome](http://fontawesome.io/)
- JS
  - [Jquery (3.1.1)](https://jquery.com/)
