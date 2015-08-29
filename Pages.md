# Site Pages

The site consists of the following pages.

    ├── about
    │   └── index.html
    ├── contact
    │   └── index.html
    ├── downloads
    │   └── index.html
    ├── events
    │   └── index.html
    ├── faq
    │   └── index.html
    └── models
        ├── b52-21
        │   └── index.md
        ├── b52-23
        │   └── index.md
        ├── f21-tomcat
        │   └── index.md
        ├── f22-tomcat
        │   └── index.md
        └── f24-tomcat
            └── index.md

## Available Front-Matter

- `title` - The page title appears in the browser tab (preceded by the site name), search listings, and social links.
- `description` - The page description will be utilized by search engines, and social networks.
- `layout` - The system current has only two page layouts available `default` (default) and `model` (utilized for boat model pages.
- `social_image` - Location of image used for social media cards and link images. **Note** images should be 600x315 pixels.
- `sitemap` - This section is used to assist system in generating the `sitemap.xml`.
   -  `exclude` - Excludes a file from being listed in the `sitemap.xml` file. Values can be `yes` or `no` (default).

## Model Specific Front-Matter

The following is front-matter that is only useful on pages which utilize the `model` layout.

- `series` - Only available with the `model` layout. This will allow the page to appear in the series navigation on the homepage. Possible values are `b52` or `tomcat`.
- `msrp` - Only available with the `model` layout. This information is provided to twitter when a product link is shared.
- `selector_image` - Only available with the `model` layout. The image provided will appear in the series navigation on the homepage. See Image Sizes wiki page.
