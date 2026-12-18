# TODO

Build items for the free version, from the competitor and gap report. Tackle them one at a time.

Context: the Hugo-to-database companion tool will be **Javert** (javert.app). Features beyond these go on the Pro waitlist at valjean.app.

- [x] 1. **Hugo permalinks config from WordPress's `permalink_structure`.** Read it from wp_options in the dump and write Hugo's `permalinks` config, so most posts keep their URLs with no aliases.
- [x] 2. **URL coverage report in `check`.** Rebuild every old URL from the dump (posts, pages, attachments, term archives, author pages, feeds) and report whether each maps to a page, an alias or a redirect, or is missing.
- [x] 3. **Redirects for `?p=`, `?page_id=` and `?attachment_id=`.** Exact-match query rules keyed on wp_id: `.htaccess` RewriteCond, an nginx `map $arg_p`, and Netlify's query-parameter syntax in `_redirects`.
- [x] 4. **Redirect feed paths.** Exact-path rules for `/feed/`, `/category/x/feed/` and `/comments/feed/`, pointing to Hugo's `index.xml`.
- [x] 5. **Store the WordPress GUID in front matter.** Add `wp_guid` next to `wp_id` so a feed template can reuse it; the template itself is a README snippet.
- [x] 6. **Content cleanup pass.** Strip `<!-- wp:… -->` comments, port wpautop for classic posts, decode entities in titles and excerpts, and drop empty or style-only spans.
- [x] 7. **Normalize image URLs.** Map `-WxH` and `-scaled` suffixes to the original file, strip Jetpack Photon (`i0.wp.com`) and `?resize=`, treat http, https and www variants as one host, and use the largest file that exists.
- [x] 8. **Convert bare oEmbed URLs.** A YouTube, Vimeo or Gist URL alone on a line becomes Hugo's built-in shortcode; anything else is left unchanged.
- [x] 9. **Write `unknown-shortcodes.txt`.** List every shortcode left unconverted, with a count and the posts it appears in.
- [x] 10. **Normalize code blocks from common highlighters.** Convert `language-x` classes, SyntaxHighlighter `[code lang=]` and Crayon `lang:x` to fenced blocks, and report the rest.
- [x] 11. **Featured image and excerpt.** Map `_thumbnail_id` to a cover image in the bundle, `post_excerpt` to summary, and `<!--more-->` to Hugo's summary divider. (Today `_thumbnail_id` becomes `images` and the excerpt becomes `description`; the image is not yet in the bundle, and `<!--more-->` is not handled.)
- [x] 12. **Custom post types and page hierarchy, opt-in.** Types listed in the site file go to `content/<type>/`, and `page_parent` becomes nested bundles. (Partly there: `post_types` and nested page paths exist; check where custom types land.)
- [x] 13. **Postmeta allowlist.** Copy named meta keys into front matter when the value is a plain scalar; report serialized PHP values instead of guessing.
- [x] 14. **Detect encoding problems in `check`.** Warn on mojibake such as `â€™` (latin1 tables holding UTF-8). Warn only; don't fix.
- [x] 15. **Front matter mapping in the site file.** Rename or drop fields, remap authors, set lastmod, and write theme-specific keys such as PaperMod's `cover.image`, with presets for one or two popular themes.
- [x] 16. **Comment archive partial.** Ship a small Hugo partial that renders `comments.json` read-only under each post. (The README has a sample partial; ship it as a file.)
- [x] 17. **Read big dumps without big memory.** Read the dump in chunks (`dump.read_buffer`, default 256MB, or `"all"`), keep only the site's tables, drop revisions as they are read, and store postmeta compactly.
