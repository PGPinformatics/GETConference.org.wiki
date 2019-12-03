<!-- # Jekyll Plugins & Site Components -->

Jekyll works with plugins that handle things like Caching, Sitemaps, SEO, Redirection, etc.

<!-- MarkdownTOC -->

* [GitHub Pages](#github-pages)
* [Local Development](#local-development)
* [Jekyll Without Plugins](#jekyll-without-plugins)
* [Plugin Docs](#plugin-docs)
* [Jekyll SEO Tag](#jekyll-seo-tag)
* [Prefix-Free](#prefix-free)

<!-- /MarkdownTOC -->

<a id="github-pages"></a>
## GitHub Pages

GitHub Pages restricts what plugins it will allow to run. While you can run other plugins locally, their effects might not show up on GH Pages - so it's best to stick with what's on the Approved list. I've made an exception for the [jekyll-admin](https://github.com/jekyll/jekyll-admin) plugin.

GitHub Pages Default Plugins:

* `jekyll-coffeescript`
* `jekyll-gist`
* `jekyll-github-metadata`
* `jekyll-paginate`
* `jekyll-relative-links`
* `jekyll-optional-front-matter`
* `jekyll-readme-index`
* `jekyll-default-layout`
* `jekyll-titles-from-headings`

GitHub Pages Optional Plugins:

* `jekyll-feed`
* `jekyll-redirect-from`
* `jekyll-seo-tag`
* `jekyll-sitemap`
* `jekyll-avatar`
* `jemoji`
* `jekyll-mentions`
* `jekyll-include-cache`

<a id="local-development"></a>
## Local Development

FOr local development, you might not want to have all the plugins running, as they may slow things down. Example: there's no reason you'd need `jekyll-feed` or `jekyll-seo-tag` off. A good way to deal with this is to have an untracked secondary config file (see [Using Git](Using-Git)).

I'd recommend setting your local plugins in `_config_local.yml` to the following:

```yaml
plugins:
  - github-pages
  - jekyll-admin
  - jekyll-include-cache
  # - jekyll-feed
  - jekyll-redirect-from
  # - jekyll-seo-tag
  # - jekyll-sitemap
  - jekyll-titles-from-headings
```

<a id="jekyll-without-plugins"></a>
## Jekyll Without Plugins

While plugins are super useful for most things, sometimes a plugin-less solution ends up being better. For example, the Search Bar was implemented using [Simple Jekyll Search](https://github.com/christian-fei/Simple-Jekyll-Search)

<a id="plugin-docs"></a>
## Plugin Docs

Here are links to the Plugins' documentation pages

* https://github.com/jekyll/jekyll-admin
* https://github.com/jekyll/jekyll-feed
* https://github.com/benbalter/jekyll-include-cache
* https://github.com/jekyll/jekyll-redirect-from
* https://github.com/jekyll/jekyll-seo-tag
* https://github.com/jekyll/jekyll-sitemap
* https://github.com/benbalter/jekyll-titles-from-headings

<a id="jekyll-seo-tag"></a>
## Jekyll SEO Tag

See [jekyll-seo-tag - Basic Usage ](https://github.com/jekyll/jekyll-seo-tag/blob/master/docs/usage), as well as [jekyll-seo-tag - Advanced Usage](https://github.com/jekyll/jekyll-seo-tag/blob/master/docs/advanced-usage.md) for more info

The SEO tag will respect the following YAML front matter if included in a post, page, or document:

* `title` - The title of the post, page, or document
* `description` - A short description of the page's content
* `image` - URL to an image associated with the post, page, or document (e.g., /assets/page-pic.jpg)
* `author` - Page-, post-, or document-specific author information (see Advanced usage)
* `lang` - Page-, post-, or document-specific language information

Note: Front matter defaults can be used for any of the above values as described in advanced usage with an image example.

<a id="prefix-free"></a>
## Prefix-Free

A script that lets you use only unprefixed CSS properties everywhere. It works behind the scenes, adding the current browser’s prefix to any CSS code, only when it’s needed.

Including it is as simple as adding a line of code to `_includes/head.html`

```html
<!-- _includes/head.html - no more CSS Prefixing!! -->
<script src="{{ "/scripts/prefixfree.min.js" | relative_url }}" type="text/javascript" charset="utf-8" async></script>
```

See [Github - prefix-free](https://github.com/LeaVerou/prefixfree) docs for more info.
