# constructionacademy-showcase

![Before and after](images/cover.png)

How I rebuilt [constructionacademy.id](https://constructionacademy.id), the training site of PT Insan Cemerlang Adikarya (ICA), as a wireframe first and then as a WordPress site on GeneratePress and GenerateBlocks, both free.

The site content is in Indonesian. Everything else in this repo is in English.

![Overview board](images/1-overview.png)

## Summary

- **Client:** Indonesia Construction Academy (ICA), a training and certification provider for the construction industry.
- **Job:** Replace a site built on Cozy Blocks and the Mighty Plumbers theme with a lighter one that the team can edit themselves.
- **Result:** 60 published pages, posts and courses on GeneratePress and GenerateBlocks, built from an approved wireframe.
- **Duration:** 9 days: 7 days to build the framework (sitemap, design system, wireframe) and 2 days from staging to live.

## Before and after

| Before | After |
| --- | --- |
| [screenshot] | [screenshot] |

## Preparation

1. Audited the old site: page list, course data, forms, redirects, plugins.
2. Wrote the sitemap and agreed it with the team.
3. Defined the design system: colours, type, components and tokens.
4. Built a static wireframe for every page type and deployed it to Vercel, so the team could review real pages before any WordPress work started.

## Tools

| Purpose | Tool |
| --- | --- |
| Theme and blocks | GeneratePress (free), GenerateBlocks (free) |
| Wireframe hosting | Vercel, GitHub |
| Writing pages into WordPress | WordPress REST API, driven from the browser with Claude in Chrome |
| Screenshots | Playwright |
| Forms | Fluent Forms |
| Redirects and SEO | SlimSEO |
| Hosting and cache | Hostinger, LiteSpeed |

## Sitemap

![Sitemap whiteboard](images/sitemap.png)


## Design system

![Design system board](images/2-design-system.png)

- **Colour:** navy `#12284C`, red `#C8102E`, paper `#F3F1ED`, plus tints and a neutral ramp.
- **Type:** Fraunces for headings, Plus Jakarta Sans for body text. Both are self-hosted.
- **Contrast:** every text pair on the board was measured. White on red is 5.9:1, which passes AA but not AAA.
- **Tokens:** 13px button radius, 999px pills, a one-pixel shadow ring, and one ease-out curve for motion.

## Wireframe

![Full wireframe](images/wireframe.png)


## The final site

![Website design board](images/3-website-design.png)
![Mobile board](images/4-mobile.png)
![Other pages board](images/5-other-pages.png)

## Process

1. Sitemap and content inventory.
2. Design system and wireframe, reviewed on Vercel.
3. Page templates rebuilt as GenerateBlocks, with styles kept local to each block.
4. Pages, courses and the Webinar category created through the REST API, then checked in the block editor for invalid blocks.
5. Forms, redirects and SEO settings configured and tested.
6. Migration from the test site to the live domain.
7. Post-launch checks: every URL, every form, mixed content, sitemap, canonical tags and indexing.

## Challenges and fixes

| Challenge | Fix |
| --- | --- |
| Browser tabs went to sleep mid-task and returned empty pages | Opened a fresh tab for each job |
| Long scripts timed out after about 45 seconds | Split the work into small calls and returned compact JSON |
| Output containing `=` was blocked as query-string data | Returned arrays instead of raw strings |
| A parallel crawl of 60 URLs returned HTTP 500 on some pages | The host was throttling. A serial crawl returned 200 for all 60 |
| Hostinger refused to copy the test site to the live domain | Migrated it manually instead |
| Old URLs would break after the move | Added 10 redirects in SlimSEO and checked that every target uses the live domain |
| Stale pages after the switch | Cleared both the LiteSpeed cache and the Hostinger CDN cache |
| Mobile PageSpeed stayed near 70 while desktop was near 100 | The lazy-loaded hero image delayed the largest contentful paint by about 2 seconds. Turned off LiteSpeed image lazy loading and cleared the LiteSpeed and CDN caches. See Results. |

## Results

- All 60 live URLs return 200, with no reference to the test domain and no mixed content.
- Three forms deliver to the team inbox. A test submission on the live site arrived.
- Search engines can index the site. The sitemap and canonical tags are correct.
- PageSpeed Performance: mobile 51 to 93, desktop 62 to 96, compared with the previous site. Accessibility, Best Practices and SEO score 100 on the new site.

![PageSpeed before and after](images/6-pagespeed.png)

## Links

- Live site: https://constructionacademy.id
- Wireframe: https://constructionacademy-dummy.vercel.app
- Author: [yusabdul.com](https://yusabdul.com)
