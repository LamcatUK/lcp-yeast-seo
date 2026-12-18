=== Yeast SEO ===
Tags: seo, schema, sitemap, meta description, open graph
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 0.25.2

Per-post SEO controls for titles, descriptions, social tags, canonical URLs and schema, with XML sitemaps. Built to replace Yoast one feature at a time.

== Description ==

* Per-post title, meta description, indexing, canonical URL, Open Graph and Twitter/X fields, edited in a modal in the block editor.
* Title templates and an automatic description for pages that have none of their own.
* Automatic structured data (WebSite, WebPage, Article, BreadcrumbList), plus hand-written JSON-LD per page and an Organization node.
* XML sitemaps with images, per-post-type inclusion, and a `robots.txt` Sitemap line.
* Import / Export tab: bulk titles and descriptions by CSV or XLSX, and one-step migration from Yoast, Rank Math or SEOPress.

== Installation ==

1. Copy the plugin folder into `wp-content/plugins/`.
2. Activate it.
3. Configure it under **Yeast SEO** in the admin menu.

== Testing ==

Unit tests need no WordPress or database:

    composer install
    composer test

After every deploy, run the smoke test against the live site. It checks the sitemaps are served directly (no redirects), are valid, and only use tags search engines accept:

    LCP_SMOKE_URL=https://example.com LCP_SMOKE_ARCHIVE=/guides/ composer test:smoke

== Changelog ==

= 0.25.2 =
* Fix: on a local development site over plain http (.local, .test, localhost), opening the sitemap in a browser showed raw XML instead of the formatted view, because browsers send no Sec-Fetch headers there. Live sites behave as before.

= 0.25.1 =
* Fix: exported CSVs showed odd characters in Excel ("Womenâ€™s Wellness Walks in Surrey â€“ Back on Track" for "Women’s Wellness Walks in Surrey – Back on Track"). The files were correct UTF-8, but without the byte-order mark Excel guesses Windows-1252. The export, the skipped-rows file and the backup now start with the UTF-8 mark, so Excel, Numbers and Sheets all read them correctly.
* Fix: the importer repairs text that has been through the wrong character set, so a file that was opened and re-saved in Excel cannot write garbled characters back into your site. A file saved as plain Windows-1252 "CSV" is converted, and text already garbled ("â€™", "Ã©") is put back, but only when the repair is exact: ordinary text that happens to contain "Ã" or an emoji is left alone.

= 0.25.0 =
* New: readable copies of the sitemap, for tools that cannot read XML (some AI assistants reject `application/xml`). Tick "Readable copies" under XML sitemaps. `/sitemap.txt` lists every address, one per line, as `text/plain`. `/sitemap.json` is `application/json`: the site's content types and taxonomies with their terms, then the pages. Add `?type=<content type>` for one type and `&full=1` for whole records (plain-text content and excerpt, dates, taxonomy terms, the custom fields registered for the REST API, and the featured image with its alt text and caption). Long lists are paged (500 short entries or 25 whole records a page) and carry a `next` address.
* The XML sitemap is not changed. The copies list exactly the pages the XML sitemap lists and leave out anything password protected. They are off until ticked, need no rewrite rules, and are cached for five minutes.
* Not sent by default: an `X-Robots-Tag: noindex` header, because some tools refuse to read a response marked noindex. `add_filter( 'lcp_yeast_seo_feed_noindex', '__return_true' );` adds it.

= 0.24.5 =
* Fix: the post and page lists were unreadable on sites with several extra columns (for example custom taxonomies). The Title and those columns were squeezed to a few pixels, so their text wrapped one letter per line, while the SEO Title, Meta Desc. and Schema columns took nearly half the width. The list now sizes its columns by content, keeps the SEO Title and Meta Desc. text to one line with an ellipsis (the whole text shows on hover), and gives Title a sensible minimum. The "too long" and "noindex" badges stay visible beside the text.

= 0.24.4 =
* Changed: IndexNow is switched off. Many shared hosts have their outgoing address throttled by the search engines, so submitting from the site fails, and the plan is to submit from outside it. The pinging, the queue, the settings card, the button and the dashboard line are dormant; the code is kept in `inc/indexnow.php` and comes back with `add_filter( 'lcp_yeast_seo_indexnow_feature', '__return_true' );`. Your IndexNow setting is kept while it is off.
* Kept: the key file. An external submitter needs the site to serve its key at `/{key}.txt`, so a key that was generated earlier is still served. Nothing else is done with it, and no key is made while the feature is off.

= 0.24.3 =
* Fix: each ping attempt was logged twice, once per endpoint, which looked like duplicate sends. It is now one row per attempt, naming the endpoint or endpoints asked.
* Changed: the second endpoint (Bing's own) is tried only when the first is down, meaning a server error or no answer. A "too many requests" answer is about the sender, not the endpoint, so it is no longer repeated against a second one.

= 0.24.2 =
* New: after a "too many requests" answer, sending pauses for an hour (or longer if the server asks), so pressing the button again, or a burst of edits, cannot make the throttling worse. Pages published or changed during the pause, and anything you ask to send, are queued and go out by themselves when it ends. The card says when it will resume and the button is greyed out meanwhile. A server error or a refused key does not start a pause.
* New: the dashboard widget has a Search engine pings line when IndexNow is on: when the last ping went and whether it was accepted, whether sending is paused, and how many pages are waiting.

= 0.24.1 =
* Fix: "Send every page now" gave up when the search engine answered "too many requests" and said it would try again when it would not. A busy or silent answer now queues the pages and tries again automatically, a few minutes apart (longer if the server says how long to wait), up to three times. A refused key is not retried.
* New: if the shared IndexNow endpoint is busy or failing, the same request goes to Bing's own endpoint straight away. IndexNow shares what either receives with the other engines.
* New: the ping log shows which endpoint answered and, when it was not a success, what the server said, so a refusal can be diagnosed.

= 0.24.0 =
* New: IndexNow, under General, Search engine pings. Off until you tick it. Once on, Bing, Yandex and other engines that support it are told when a page is published, changed, unpublished or deleted, instead of waiting to crawl. Google does not use IndexNow, so this does not replace your sitemap.
* Only pages in your sitemap that can be indexed are sent, and only when their text, address or Yeast SEO settings really changed. A page that was and still is noindex is not sent. Pings wait a minute so a page cache can clear, are batched and de-duplicated, and a failed send is tried again a couple of times. Nothing is ever sent from a local or test address (.local, .test, localhost) or from a site set to discourage search engines.
* The key is made for you and served at `/{key}.txt` (no file to upload). The card shows the key address and the last few pings with a plain description of each answer. "Send every page now" submits the whole sitemap once.

= 0.23.2 =
* Fix: the Open Graph type is "article" only for posts. Pages (services, contact and so on), the front page and the blog index report "website", and only articles carry the article published and modified times.
* New: when a page's own schema describes the page (a ContactPage, say) without saying how it fits the site, the automatic graph adds the missing links by @id: `isPartOf` the WebSite, the `breadcrumb`, and `inLanguage`. Links the page already has are left alone.
* New: the automatic WebPage links to a breadcrumb the theme prints, as long as the theme gives it the address Yeast SEO would have used (`{page}#breadcrumb`). A breadcrumb without that id is not linked, so nothing points at a missing node.
* New: a business repeated inside a page's own schema (for example a Service's `provider`) is output as a reference to your Organization when it carries the Organization's @id and says nothing the Organization does not already say. If it says more, or disagrees, it is left as written.

= 0.23.1 =
* Fix: the Organization was only output on the pages chosen under Display on (by default the home page), so everywhere else the automatic WebSite had no `publisher`, a post's BlogPosting had no `publisher`, and a reference to `#organization` pointed at nothing on that page. With automatic structured data on, the Organization (built from your form fields or JSON-LD, as before) is now added to every page the automatic data is output on, so those references resolve. Display on now only matters when automatic data is off. With Yoast active nothing changes.
* Fix: an article credited to the organization now points at the Organization (`{"@id": ".../#organization"}`) instead of describing a second, unnamed one inline.
* New: where a page's own schema describes your business again inline with no `@id` (for example a LocalBusiness inside ContactPage.mainEntity), and it has the same name or web address as your Organization, it is output as a reference to the Organization instead. What you saved is not changed, and a different business is left alone.

= 0.23.0 =
* New: Yeast SEO brand. The starter-jar mark now appears in the header and as the admin menu icon (one colour, so it follows your admin colour scheme). The header band loses its floating bubbles, the version is plain text, status chips say what they mean ("Search engines allowed", "robots.txt edited"), and the active tab has a crust-coloured line. Headings use the Young Serif display face where it is installed (falls back to Georgia).
* New: an About tab, last in the row, with the story behind the name and a plain list of what the plugin looks after.
* New: the Organization wizard is a vertical list of steps with ticks on the ones you have done. Every step is clickable, each opens with one sentence on why it matters, and the step count is in words. On narrow screens the list collapses to "Step 3 of 6". Next is now Continue.
* New: the health jar shows a band at the level it stood before the last full scan, so you can see how far it rose.
* New: the Organization card reports "10 of 14 filled in" with a "Still missing" list. The dashboard widget leads with a small jar, one "Fix first" item and the same count.
* Changed: colours collapse into named tokens (ink, leaf, crust and the status pairs); five near-identical greys, three reds and three golds are gone. Focus rings are leaf on light backgrounds and crust on the header. At 782px and below the header runs full width, chips and tabs scroll sideways, and buttons and fields are 40px tall.

= 0.22.0 =
* New: a Yeast SEO widget on the WordPress dashboard (administrators only). It shows a warning if the site is set to discourage search engines, the last health scan's totals and the problems that affect the most pages (each links to the filtered Health tab), the Organization schema score with its single most valuable fix, how many pages can be indexed, and an import file waiting to be applied, with Apply and Cancel. It only reads stored results, so it never slows the dashboard, and it collapses to one line when nothing needs attention.

= 0.21.0 =
* New: a CSV or XLSX import dry run now keeps the file. After the check, the file name, size and settings stay at the top of the Import / Export tab with "Apply these changes" and "Cancel" buttons, so you do not have to upload it again. Apply runs exactly the rows and options that were checked; Cancel discards the file. The file is kept for 30 minutes (and survives a page reload), and files too large to keep ask you to upload again.

= 0.20.1 =
* Fix: taxonomy sitemaps (such as `work_type-sitemap.xml`) were added automatically for every taxonomy the theme uses, with no way to switch one off. They are now opt-in: each taxonomy the theme uses appears as an "archive pages" tick under XML sitemaps, Included content, and is left out of the sitemap until ticked. A taxonomy whose archive is set to noindex is still never listed. Sites that had a taxonomy sitemap since 0.17.0 will lose it until it is ticked.

= 0.20.0 =
* New: an Organization wizard on the Schema tab. It works through six steps (business, brand, contact, where you work, hours, review), with every answer prefilled from your current Organization (from the form fields or the pasted JSON-LD), so you change only what you want to. You can change or clear values, tick "I work from home" to drop the street address and map position, and choose to keep, replace or remove the opening hours. The last step previews the JSON-LD and the score before and after, and nothing is saved until you press Save. A saved result goes into the JSON-LD source (carrying your form details across if you used the form fields) and an Undo link restores what you had. Anything you did not change is left exactly as it was, including a logo's size and a contact point's extra details. Enter in a field moves on rather than saving.

= 0.19.0 =
* New: a live JSON-LD checker under the schema box in the page modal, the classic editor box and the Organization box on the Schema tab. It reports problems as you type, with the line and column for broken JSON: curly quotes, trailing commas, a pasted `<script>` wrapper, single quotes and comments are explained in plain words. It checks the structure, not the whole vocabulary: a missing `@context` or `@type`, misspelt types ("Did you mean LocalBusiness?"), required properties for common types (Service, LocalBusiness, FAQPage, articles, events and more), ids defined twice, references to ids not in the block (advice only), empty values, addresses that aren't full web addresses, unreadable dates and placeholder text.
* Change: the organisation score no longer penalises a service-area business for having no street address (a country is enough, and map coordinates aren't scored), two profiles are enough for the profiles check, and the legal name is no longer scored.

= 0.18.0 =
* New: Organization schema score on the Schema tab. It reads your Organization (from the form or the pasted JSON-LD, following references inside a graph), scores it out of 100 across Identity, Brand, Contact, Local details and Trust, lists what is missing with the points each is worth, and gives advice that fits the source you use, with a snippet to paste for JSON-LD. Local-business checks (opening hours, map position, area served, price range) only count for local business types.
* New: the Health scan now also checks image alt text (an image with no alt attribute, or an alt that is only a file name; empty alt is accepted as decorative), broken links (checked after the page scan, cached, from a stored list only), and orphan pages (no other scanned page links to them). Each page row gets a third "Content" mark, and there is a "Re-check all links" button. Filter: `lcp_yeast_seo_health_max_links`.
* Groundwork (no screen yet): the merge logic for a question-and-answer that will fill in the missing Organization details.

= 0.17.0 =
* New: SEO for category, tag and other taxonomy pages, author pages, date pages, search results and post-type archives. Only the archives the active theme actually uses are offered. A theme counts as using one if its templates link to it (the_category, get_the_term_list, archive and author blocks and so on), it has a template for it, it is in a menu, or the theme has a general archive template; WooCommerce themes use the product taxonomies. The Archives card on the General tab lists what was found and why, tucks the rest into a collapsed section, and has a "Scan the theme again" link. Filter: `lcp_yeast_seo_archive_in_use`.
* New: per-archive title templates (with `%term%`, `%author%`, `%date%`, `%search%` or `%archive%`, plus `%sitename%`, `%tagline%` and `%sep%`, a live preview, and the page number added on later pages), a noindex choice, and a meta description for post-type archives.
* New: title, description, noindex / index, canonical and social image fields on term edit screens and on author profiles, shown only for taxonomies and authors the theme uses. Empty fields fall back to the archive settings, then to the term's own description or the author's biography.
* New: "Ask search engines not to index archives this theme doesn't use", for pages that exist at their addresses but are never linked to. Off by default; recommended.
* New: taxonomy sitemaps (`category-sitemap.xml` and so on) for the taxonomies the theme uses, listing terms that have posts and are not noindex. Marking an archive noindex removes its sitemap.
* Archive pages now print a meta description and Open Graph and Twitter tags, like posts do.

= 0.16.1 =
* New: a separate "Clear data left by another SEO plugin" panel on the Import / Export tab, for when you have migrated what you want and want the rest gone. Choose the plugin (Yoast SEO, Rank Math or SEOPress) and either everything it stored on pages (found by its key prefix, so focus keyphrases and social settings go too) or just the title, description, noindex and canonical. "Download backup (CSV)" gives you every value that would be removed, and removal needs a confirming tick, because it cannot be undone. Yeast SEO's own data can never be matched, and the other plugin's own settings and database tables are not touched. When nothing is left the panel hides.
* Change: the tick-box that 0.16.0 added to the Migrate form is removed. It only removed values that were already copied, which left anything you chose not to migrate behind.

= 0.15.2 =
* Change: the results of an import, migration or dry run are redesigned. Each page is its own block with a status chip, one URL, and a line per field showing New, Changes, Matches, Kept, Turned on or Turned off. A change shows the current value and the new one stacked, so you can see exactly what would happen. A summary shows how many would change, are unchanged or were skipped, with filter buttons to look at just one group. Skipped rows show their reason and can still be downloaded to fix and upload again.

= 0.15.1 =
* Change: import and migration results now compare every value with what the page has now. Each field gets its own line: it matches the current value, is new (nothing there yet), changes from "old" to "new", or is kept because overwriting is off. A value that already matches is no longer rewritten, so those rows show as Unchanged and the dry-run summary counts how many already match or would be kept.

= 0.15.0 =
* New: migrating from Yoast SEO, Rank Math or SEOPress now also copies each page's noindex setting and canonical URL, not just the title and description. A "Copy" choice lets you pick which. A canonical that only points back at the page itself is skipped. Noindex is only ever added (index is the default), and a page that was saved as "index" still receives it, so a noindex is not lost in the move. The dry run reports both. Nothing is deleted from the other plugin.
* New: the CSV / XLSX import and export now carry `Noindex` and `Canonical` columns as well as title and description. In the Noindex column, `noindex` (or yes / true / 1) turns noindex on; `index` (or no / false / 0) turns it off, but only when "Overwrite" is ticked. A blank cell leaves the page alone, so a canonical cannot be cleared from a spreadsheet. A canonical that points at the page itself is skipped. The skipped-rows download includes the new columns.
* Change: the Migrate panel on the Import / Export tab is hidden unless Yoast SEO, Rank Math or SEOPress data is found on the site, and the first source that has data is pre-selected.

= 0.14.0 =
* Change: the General tab is reorganised and tidied. Settings rows now share one left edge with the card headings, with the label on the left and the control and its help on the right (stacked on a phone). Sections are renamed by what they do: Search listings, Social sharing and XML sitemaps.
* New: title templates show a live preview of the title they produce, and the tags are buttons that insert themselves at the cursor with spacing. The separator has quick-pick buttons for the common characters.
* New: sitemap post types are pills showing how many items each contains, the sitemap link sits beside the on/off switch, and the options under a switched-off sitemap dim.
* No setting names or saved values change; saving the form writes exactly the same options.

= 0.13.3 =
* Change: the per-page Open Graph and Twitter/X images in the Yeast SEO modal are now picker-first: a preview with Choose / Change image and Remove, instead of a URL box. The classic-editor meta box gets the same media-library picker.
* New: when a page has no image of its own, the field shows the image that will actually be used (the featured image, or the site default) and says so, and the modal's link preview now uses the featured image too.
* Fix: the help text said the social image falls back straight to the site default. The real order is the page's own image, the featured image, the first image in the content, then the site default.

= 0.13.2 =
* Change: the default social image is now chosen from the media library (with upload) instead of typing a URL. It shows a preview and has Change and Remove buttons. An image already saved as a URL is kept and shown.

= 0.13.1 =
* New: "Re-check pages with warnings" beside "Re-check pages with errors" on the Health tab. Each button shows how many pages it covers and hides itself when there are none.

= 0.13.0 =
* New: bulk actions on the Posts, Pages and other list tables. Select items and choose "Yeast SEO: set to noindex" or "Yeast SEO: set to index" from Bulk actions. It sets the same Robots value as the Yeast SEO modal, so sitemaps, the robots meta tag and the Health scan follow it. Items that already have that value are left alone, items you can't edit are skipped, and a notice reports the counts. If the whole site is set to discourage search engines, setting items to index says they will still output noindex.

= 0.12.6 =
* New: click an entry under "Fix these first" to list just the pages with that problem, with a bar saying what is shown and a button to show all pages again.
* New: an "Errors" filter beside All, Needs attention and Healthy on the Health tab.

= 0.12.5 =
* Fix: the Health scan no longer follows a page's redirect to another site. A page that redirects off-site (a Shop page sent to a booking service, for example) is reported as "redirects to ...", with a note that it shouldn't be in the sitemap, instead of failing with a connection or TLS error from the other site. Redirects within the site are still followed.

= 0.12.4 =
* New: "Re-check pages with errors" on the Health tab runs the scan again for just the pages currently showing errors, such as ones that timed out or were fixed since. The button shows how many, and hides itself when there are none.

= 0.12.3 =
* Fix: the Health scan no longer hangs on a site whose server can't connect to its own public address (for example behind a CDN or firewall that blocks the host's IP, which showed as `cURL error 28: Failed to connect … port 443`). When the normal fetch can't connect, the scan retries through the server's own IP while keeping the site's hostname, and remembers the route that worked for an hour.
* Fix: a slow or unresponsive page no longer stalls the scan. Each request stops starting new pages after 20 seconds, the browser times out and retries a slow batch one page at a time, and a page that still won't answer is skipped and reported at the end instead of stopping the scan.
* Filter: `lcp_yeast_seo_health_request_args` changes the scan's request timeout, user agent or headers.

= 0.12.2 =
* Health: references to the site's own Organization or WebSite (`/#organization`, `/#website`) are no longer reported as undefined on pages that don't print them. Those two entities belong on the home page, and other pages pointing at them by `@id` is a normal pattern. Any other undefined reference is still reported.

= 0.12.1 =
* Fix: on a theme that marks up the site as a WebSite itself (microdata such as `itemtype="http://schema.org/WebSite"` on the body), the plugin stood down from printing its own WebSite but still pointed each page's `isPartOf` at `#website`, so the reference matched nothing. It now only adds that reference when it prints the WebSite itself.

= 0.12.0 =
* New: the Health tab now checks each page's search listing as well as its schema. Per page it reports a missing or empty title or meta description (errors), titles over 60 or under 15 characters and descriptions over 160 or under 70 (warnings), a missing canonical link or one that points elsewhere, a missing or repeated H1, and missing `og:title` / `og:image`. The same title or description used on more than one page is an error. Pages marked noindex are only noted, since they aren't meant to appear in results.
* Each page row shows separate Schema and Meta marks, tags every problem with its area, and shows the title and description found with their lengths. The jar counts a page as healthy only when both pass.
* Pages scanned under 0.11.0 show Meta as "Not checked" until they are scanned again.

= 0.11.0 =
* New: Health tab. Scans every page in your sitemaps the way a visitor gets it (so schema printed by theme blocks is included) and reports pages with no structured data, invalid JSON-LD, a missing `@context` or `@type`, duplicate entities, `@id` references that point at nothing, and missing recommended properties on articles, breadcrumbs, FAQs and local businesses. Each problem comes with a plain-language fix, "Fix these first" ranks the problems that affect the most pages, and any page can be checked again on its own. A starter jar shows the share of healthy pages.
* New: refreshed admin design. A header band with live status chips and the tabs, settings sections as cards, a sticky save bar, and consistent styling on every tab.
* Filters: `lcp_yeast_seo_health_max_pages` (default 500).

= 0.10.0 =
* New: robots.txt editor on its own tab. Rules saved there replace WordPress's default robots.txt, and the sitemap index line is still added automatically.
* Safeguards: saving is blocked if the rules would hide the whole site from Google or Bing (`Disallow: /`) or exceed 500 KiB, unless "Save anyway" is ticked. Blocked CSS, JavaScript or images, typos in directives, rules before any User-agent line and relative Sitemap URLs are flagged as warnings.
* A physical robots.txt in the site root is detected (the web server serves it instead of WordPress). "Take over" copies its rules into the editor and renames the file with a timestamp, keeping it.
* Fix: the sitemap line is no longer added to robots.txt on sites set to discourage search engines (WordPress passes a boolean here in current versions, which the check didn't handle).
* Fix: the settings page now shows its save notices (including warnings such as an invalid Organization JSON-LD). WordPress only prints them automatically on its own Settings pages, so they were being silently dropped.
* After saving, a live check compares what the site really serves with the saved rules.

= 0.9.1 =
* The Schema column in admin lists shows a muted grey "A" for pages that have no schema of their own but get it generated automatically (the tooltip lists the types), instead of a red cross. Only exceptions use colour.

= 0.9.0 =
* New: Article author setting on the Schema tab: credit posts to the post's author (a Person, as before) or to the site as an Organization, for sites that publish under one name.
* Change: posts now get `BlogPosting` rather than `Article` by default (filter `lcp_yeast_seo_auto_schema_article_types` to change).
* New: per-kind switches on the Schema tab (WebSite, WebPage, Article/BlogPosting, BreadcrumbList, posts-page list). All on by default; each is still only added where the page doesn't already have it.
* The plugin now covers everything a theme typically prints by hand for posts and the posts-page index, so those can be removed from the theme. Breadcrumbs and FAQ schema printed by theme blocks are detected and left alone.

= 0.8.1 =
* Fix: automatic structured data no longer duplicates schema a theme or another plugin prints in the page body (for example a breadcrumbs block). The page output is scanned for JSON-LD and microdata, and only the types that are missing are added, inside `<head>`. Return false from `lcp_yeast_seo_auto_schema_scan_output` to skip the scan and print in `wp_head` as before.

= 0.8.0 =
* New: the posts page (and a front page that lists latest posts) now carries an `ItemList` of the posts it shows as the `CollectionPage`'s `mainEntity`, with positions that continue across pages, plus `about` pointing at the Organization when there is one. Posts set to noindex are left out. Paginated pages use their own URL.

= 0.7.1 =
* Fix: the canonical tag on archives and the posts page no longer echoes query-string parameters such as `utm_source`, `fbclid` or a cache-busting `v`, which made every tracked URL its own canonical. Only arguments WordPress itself uses (such as `paged`) are kept; filter: `lcp_yeast_seo_canonical_query_args`.

= 0.7.0 =
* New: title templates per post type (tags: %title%, %sitename%, %tagline%, %sep%) and a configurable separator. Empty templates keep WordPress's normal titles.
* New: automatic meta description from the excerpt or the start of the content, when a page has none. Open Graph and Twitter descriptions fall back to it.
* New: automatic structured data for pages and posts (WebSite, WebPage or CollectionPage, Article, ImageObject, BreadcrumbList). Types a page's own schema field already declares are not generated. Off when Yoast is active; switch off under Schema. Filter: `lcp_yeast_seo_auto_schema_nodes`.
* New: sitemaps list each page's lead image and content images (`image:image`, up to 10 per page; filter `lcp_yeast_seo_sitemap_max_images`).
* New: `robots.txt` gets a `Sitemap:` line for the index.
* New: Import / Export tab, ported from cbp-update-metadata. CSV and XLSX import by URL with dry run, CSV export from Yeast, Yoast, Rank Math or SEOPress with template variables resolved, and direct migration from those plugins.
* New: the editor modal quietly notes when another page uses the same title or description, and when no social image is set anywhere.
* Fix: the `<meta name="description">` tag no longer takes its value from the Open Graph description override.
* Dev: PHPUnit unit tests and a post-deploy sitemap smoke test.

= 0.6.0 =
* Settings page split into General and Schema tabs.
* Organization schema is raw JSON-LD only; the field editor is hidden behind the `lcp_yeast_seo_org_fields_ui` filter.
* Schema column in admin lists.
* Hide Yoast wording and Yoast-only checks when Yoast is not active.

= 0.5.2 =
* Fix: removed the custom `lcp:count` tag from the sitemap index, which Search Console rejected.

= 0.5.1 =
* Fix: sitemap files are no longer redirected to a trailing-slash URL, and a slashed request now redirects to the slashless one.

= 0.5.0 =
* Per-post canonical URL override.
* Sitemaps show a readable HTML view in browsers, replacing the XSL stylesheet.
* og:type is `website` on the front page; article pages output published and modified times.
* og:image falls back to the featured image, then the first block image.
* Over-long titles and descriptions are flagged in the list columns and the editor modal.

= 0.4.0 =
* Per-post fields apply to the posts page when it is shown as the blog index.

= 0.3.0 =
* Canonical tag for non-singular views (posts page and archives).

= 0.2.0 =
* Initial release: per-post title, description, robots, Open Graph and schema, in a block-editor modal.
