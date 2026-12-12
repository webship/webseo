# Web SEO

Most needed contributed modules and configurations for search engine optimization.

## Default recipe

`recipes/default` sets up:

- Meta tags, Schema.org metatags, XML sitemap, Yoast SEO, Google Analytics and
  Google Tag.
- The description meta tag of a node is its `field_summary`, the summary field
  of the Webship content types.
- Breadcrumbs (Easy Breadcrumb) with Schema.org `BreadcrumbList` markup. Easy
  Breadcrumb adds it in the template of the breadcrumb block, which a Display
  Builder page layout does not use: Web SEO adds it to the pages a page layout
  draws with the breadcrumb, once.
- URL aliases with Pathauto and the "Menu Path" pattern.
- Redirects, the redirects admin view and redirect 404 handling. Content
  editors can administer redirects.
- Page caching for 15 minutes and aggregated CSS and JavaScript.

## Sponsor

This project is free and open source. If it helps your team, please [sponsor Webship](https://webship.co/sponsor). Sponsorship keeps the Webship projects working with every new Drupal release.
