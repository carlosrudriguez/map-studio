# Contributing to Map Studio

## Report a problem

[Search existing issues](https://github.com/carlosrudriguez/map-studio/issues) first.
For a new report, include your WordPress and PHP versions, theme, browser and
viewport width. Name the base map and region, list the steps to reproduce the
problem, and describe what you expected and what happened. Remove site credentials,
private URLs and unpublished content from screenshots and examples.

## Set up a development site

1. Fork this repository and clone your fork into `wp-content/plugins/map-studio`
   on a local WordPress site running PHP 8.0 or newer.
2. Activate Map Studio in **Plugins**, then open **Map Studio → Maps**.
3. Create a map with two populated regions and one empty region. Enable the
   region list and search. Publish it and paste its shortcode into a test page.

The plugin runs directly from source. No Composer or npm install is needed.
Use a Git checkout for development because release archives omit the tests.

## Check a change

Run these commands from the repository root with PHP, Node.js and Git available.

```sh
git ls-files -z '*.php' | xargs -0 -n1 php -l
php tests/contracts.php
git ls-files -z '*.js' | xargs -0 -n1 node --check
```

The contract suite also runs the duplication checks. For a bug fix, add a
regression case when possible. CI checks PHP 8.0 through 8.5 and JavaScript syntax.

For interface changes, check the affected behavior in WordPress on desktop and
mobile. Try a region on the map and in the list, search with and without accents,
close the bubble and reset the zoom. Confirm empty regions stay inactive and
a second shortcode on the same page works independently.

## Preview the sample

Run `php -S 127.0.0.1:8080` from the repository root and visit
[the local demo](http://127.0.0.1:8080/showcase/). The sample uses static
shortcode output and loads the plugin's frontend assets directly. It exercises
the visitor experience. Test PHP rendering and editor changes in WordPress.

The published demo uses the `gh-pages` branch. To refresh it, copy
`showcase/index.html` and `showcase/demo.css` to that branch's root, change
`../assets/` to `assets/` in the HTML, and sync `assets/css/frontend.css`,
`assets/js/viewbox-animation.js` and `assets/js/frontend.js` at the same paths.
Keep the license and `.nojekyll` file. Only publish sample content.

## Open a pull request

Use a focused branch from `main`. Explain the user-visible change and how you
tested it. Include before and after screenshots for visual changes. For new SVG
maps, include the source, license and attribution requirements, and check region
labels and identifiers against the source.
