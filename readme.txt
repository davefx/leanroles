=== LeanRoles – User Tags & Role Performance Audit ===
Contributors: davefx
Tags: user roles, capabilities, user tags, user management, multisite
Requires at least: 5.9
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 0.7.2
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Audits what your user roles cost on every request, and adds user tags: label users without creating roles that grant nothing and weigh nothing.

== Description ==

WordPress keeps every role in one autoloaded option, with each role's capabilities copied out in full, because core has no inheritance. On a membership or commerce site with forty roles that option is read, unserialized and held in memory by every PHP worker on every request — and those are exactly the sites whose traffic is mostly logged in, so page caching never gets a look in.

LeanRoles does two things about it.

**It measures.** The auditor is strictly read-only. It takes the size of your role option with `LENGTH()` in the database rather than re-serializing it in PHP, times a real `unserialize()` of it on your machine after a warm-up pass, measures the resident footprint with the result kept alive, and works out what that costs in concurrent workers. It identifies roles that grant no effective permission, roles nobody holds, roles with identical capability sets, and capabilities it cannot account for — while being explicit that "unrecognised" is not "orphaned", because custom code checks capabilities no scanner can see.

**It offers the missing primitive.** There is no way in WordPress to say "this user is a wholesale customer" without granting them permissions. There are only roles. That is why membership plugins keep inventing them: they have no alternative. A LeanRoles tag is that alternative. It appears in `$user->roles`, answers `current_user_can()`, and can be filtered on in `WP_User_Query` — and it is never written to the autoloaded option. Third-party code cannot tell the difference.

= What it does =

* The auditor, with real measurements and `wp leanroles audit --format=json`
* User tags: create, assign individually or in bulk, filter, a users-list column, CSV import and export
* The tag engine as a standalone library, `libraries/user-tags/`, that any plugin can bundle so tags cost them nothing to adopt
* WP-CLI: create a tag, assign it in bulk by role, edit or delete a role with reassignment, move a role configuration between sites, take and restore role-option backups

= Licensing =

LeanRoles uses [Freemius](https://freemius.com) for licensing, payment and automatic updates on its paid plan. Freemius is a third-party service. It is one of the two external services the plugin uses, both listed under *External services* below.

**Nothing is sent anywhere unless you say so**: by opting in, by activating a licence, or by submitting the deactivation survey described below. The plugin asks to opt in once, on activation, and skipping is a real option: skip it and the plugin works exactly as it does otherwise. Nothing about the auditor or user tags depends on it.

If you do opt in, what is shared is:

* your WordPress user's name and email address;
* the site's homepage URL and title, its language, and the WordPress and PHP versions;
* which version of LeanRoles is running, its SDK version, and whether it is active, deactivated or uninstalled;
* the list of other plugins and themes installed on the site (names, slugs, versions, and whether each is active). This one is a separate, optional permission on the opt-in screen. In the free version it comes ticked, so untick it if you do not want it sent. When you activate a licence it starts unticked.

No newsletter subscription is requested.

Activating a licence key sends the key and the site URL, so the licence can be checked and updates delivered to you.

**The deactivation survey.** Deactivating the plugin shows a short "why are you leaving?" survey. Your answer is stored on the site and sent only when the plugin is deleted:

* If you skip the survey, nothing is sent.
* If you never opted in and tick "Anonymous feedback", only the reason you chose, up to 128 characters of any text you typed, and an anonymous site identifier are sent.
* If you never opted in and submit it *without* ticking that box, the plugin opts you in at that moment and sends everything listed above for opting in, along with your answer.
* If you had opted in, your answer goes along with the uninstall notice.

Freemius' [terms](https://freemius.com/terms/) and [privacy policy](https://freemius.com/privacy/) cover what they do with it.

[What the paid plans cost, and what they add](https://davefx.com/en/wordpress-plugins/leanroles/)

= What it does not do =

It does not convert roles into tags for you. What it gives you are three independent primitives — create a tag, assign it in bulk, delete a role with reassignment — which compose into a conversion done by hand, by someone who has read the audit and accepts the risk.

Before deleting a role it tells you how many capabilities that role grants and how many users hold it. It does not tell you which of those users will actually notice the difference: answering that means computing effective capabilities per user, before and after, and the plugin does not do it. Take a backup and check for yourself.

== External services ==

LeanRoles works without any external service. Two are used, and only when somebody asks for them:

* **Freemius**, for licensing and the paid plans. It is contacted only if you opt in on activation, activate a licence, or answer the deactivation survey and later delete the plugin. What it receives in each case is set out under *Licensing* above. [Terms](https://freemius.com/terms/), [privacy policy](https://freemius.com/privacy/).
* **Plugin icons (WordPress.org)**. The "More plugins" tab of the audit screen lists the author's other plugins from a list included in this plugin; nothing is downloaded. When an administrator opens that tab, the browser shows those plugins' icons from WordPress.org (`ps.w.org`), as WordPress's own plugin installer does. [WordPress.org privacy policy](https://wordpress.org/about/privacy/).

== Installation ==

1. Upload the plugin to `wp-content/plugins/leanroles` and activate it.
2. Open **LeanRoles → Audit**. Nothing on that screen writes anything.

== Screenshots ==

1. The audit. Everything on this page is read — the size of the role option taken with LENGTH() in the database, and what it is costing you.
2. Measured cost. A real unserialize() of your own option, timed on your own machine, and what that works out to in workers and object-cache bandwidth. 3. Every role, heaviest first, with what it grants, what it denies, how many deprecated level_N entries it carries, and how many users hold it. 4. Users → Tags. Create and edit tags, with CSV import and export. 5. The users list, with a Tags column, filter links, and bulk assign and remove. 6. Tags on the user profile.

== Frequently Asked Questions ==

= Is the auditor safe to run on a production site? =

Yes, and that is the point of it. It reads. The only things it writes are a twelve-hour cache of `count_users()`, on activation a restore point of your role option.

= What happens to my tags if I deactivate the plugin? =

They stop being injected. Because they grant no capabilities, nothing about what your users can do changes. The assignments stay in the database and come back when you reactivate.

= Can my plugin use user tags without depending on LeanRoles? =

Yes, and that is the point. The tag engine is a self-contained library that ships inside this plugin and can be copied into yours: one `require_once` and you have `user_tags_add()`, `user_tags_get()` and the rest. If several plugins bundle it, the newest copy wins and they all share one set of tags. Removing LeanRoles does not remove them. See `libraries/user-tags/readme.md`.

= Will `current_user_can('my_tag')` work? =

Yes. So will `in_array( 'my_tag', $user->roles )`, `get_users( array( 'role' => 'my_tag' ) )` and `WP_Roles::is_role()`.

= Does it work on multisite? =

The auditor understands it: role options are per site and it reads the right one. Tags are per site too, since term relationships live in each site's own tables. Network-wide operations are not in this version.

= Does an object cache solve the underlying problem? =

It helps with query time and nothing else. Memory, unserialization and — with Redis — bandwidth all get worse, not better, because `alloptions` lives under a single key and crosses the wire whole on every request. The audit detects your drop-in and tones its findings down if that drop-in already compresses or splits the blob.

== Development ==

The distributed plugin has no dependencies and no build step: what is in `src/` and `assets/` is what runs. Composer is used only for the test suite, and `.distignore` keeps all of it out of the release.

    composer install
    ./tests/bin/start-db.sh      # throwaway MariaDB on 127.0.0.1:3307
    ./tests/bin/install.sh       # WordPress + the test library
    composer test                # single site
    composer test:multisite      # network
    composer test:matrix         # WordPress 5.9, 6.5 and latest
    composer lint                # standards + PHP 7.4 compatibility

Every test runs against a real WordPress install and a real database, because the risky parts of this plugin are all seams it does not own — the short-circuit contract of the metadata filters, what `WP_User::set_role()` does on its way past, how `WP_User_Query` builds a role clause. See `tests/README.md`.

== Upgrade Notice ==

= 0.7.2 =
The "More plugins" tab no longer downloads anything: its list ships with the plugin.

= 0.7.1 =
The "More plugins" tab loads its styles the standard WordPress way.

= 0.7.0 =
A "More plugins" tab on the audit screen, and a fuller account of what Freemius receives.

= 0.6.5 =
On the paid plans, converting a role with more than ten thousand holders works.

= 0.6.4 =
`wp leanroles audit --no-user-counts` and `--no-benchmark` work again.

= 0.6.3 =
Security update of the bundled Freemius SDK. Nothing in LeanRoles itself changes.

= 0.5.6 =
The author link points at davefx.com. Nothing in the plugin changes.

= 0.5.5 =
The listing now links to the plugin's own page. Nothing in the plugin changes.

= 0.5.4 =
The plugin's homepage link pointed at a source repository. It now points at the plugin's own page.

= 0.5.3 =
The rest of the line breaks. 0.5.2 fixed the paragraphs and missed the lists.

= 0.5.2 =
The plugin listing was showing paragraphs broken mid-sentence. Presentation only; the plugin is unchanged.

= 0.5.1 =
A long bulk run that stopped making progress would repeat for ever instead of stopping. It now gives up and says where, and the run stays resumable. Paid plans only; nothing else changes.

= 0.5.0 =
`wp leanroles tag export` and `wp leanroles role export` no longer take `--file`; both print to standard output, so redirect them instead. Translations now come from translate.wordpress.org rather than being bundled.

= 0.4.0 =
Adds editing a role and moving a role configuration between sites, both from WP-CLI. Spanish translation brought up to date.

= 0.3.0 =
Adds licensing through Freemius for the paid plan. It asks before sending anything, and skipping leaves the plugin fully working.

= 0.2.2 =
Housekeeping in what the archive contains. No functional change.

= 0.2.1 =
Fixes the Users → Tags menu link, which led nowhere in 0.2.0.

= 0.2.0 =
The tag screens moved to the bundled library and now live under Users → Tags rather than under the LeanRoles menu. Spanish translation added.

= 0.1.0 =
First release.

== Changelog ==

= 0.7.2 =

The "More plugins" tab no longer fetches its list from davefx.com. It shows the list bundled with the plugin, so the plugin makes no request of its own to any server, and the week's cache that older versions kept is deleted. wordpress.org does not allow a plugin to call home without the user's consent, and this did. The only thing that still leaves the browser is the plugins' icons, which it loads from WordPress.org as the plugin installer does. *External services* says so.

= 0.7.1 =

The "More plugins" tab's styles are now queued through WordPress (`wp_add_inline_style`) instead of being printed as a `<style>` tag in the page, as the wordpress.org review asks. Nothing changes on screen.

= 0.7.0 =

The audit screen has a second tab, "More plugins", listing the author's other plugins. It adds no menu entry, notice or banner. The list is downloaded from davefx.com only when an administrator opens the tab, at most once a week. The request does not name the site, and opening the tab does not run the audit. The *External services* section of this readme says exactly what is fetched and when.

That section is new. Writing it showed that the part about Freemius was wrong in two places and missing a third:

* The list of installed plugins and themes is on by default in the free version's opt-in. It is optional and can be unticked, but it was described as off.
* No newsletter is offered at all. It was described as optional.
* The deactivation survey was not mentioned. It is sent when the plugin is deleted, and if it is submitted without ticking "Anonymous feedback" on a site that never opted in, that counts as opting in. All four cases are now spelled out.

= 0.6.5 =

On the paid plans, converting a role with more than ten thousand holders refused with "too many holders to check", so the large membership tiers that most needed it were the ones it could never touch. The safety check now asks one holder per situation, meaning each distinct combination of roles and personal capabilities, since that is all that decides what anybody would lose. A site has a few dozen of those, not seventy thousand. The conversion screen also names the holder who would lose something, and what they would lose. Before, it said only "a holder would lose: capabilities".

Nothing in the free plugin changes.

= 0.6.4 =

`wp leanroles audit --no-user-counts` and `--no-benchmark` failed with "unknown parameter" on every site. WP-CLI reads `--no-something` as `something` switched off, so an option declared under its negative name can never be given; both are declared the way WP-CLI expects now, and the tests run the arguments through WP-CLI's own parser instead of handing the command an array, which is how this went unnoticed. The paid report's `--no-drift` had the same fault and the same fix.

On the paid plans, the conversion scan is quieter and more right. Taking a role from one user (`$user->remove_role()`) is no longer reported as deleting the role: after a conversion that call removes the tag, which is what the code meant. And the two review rules for direct database access now need the role's name nearby, rather than anywhere in the file, so a role called `lifetime` is no longer reported against every query in a file that mentions lifetime earnings.

= 0.6.3 =

The 0.6.2 package delivered to paid sites carried a stray directory, a copy of this plugin's own public files left over from publishing it, which did nothing but take up space. 0.6.3 is 0.6.2 without it, and the build now refuses to package any file the source does not track. The plugin directory never received 0.6.2, so here this is simply the Freemius SDK security update below.

= 0.6.2 =

The bundled Freemius SDK goes from 2.13.4 to 2.13.5, a security release: error messages, emails and URLs in its admin notices are escaped, a notice that built HTML out of the address bar is gone, only an administrator can opt a site in, and the pricing page no longer lets the query string override the plugin's own data. Nothing in LeanRoles itself changes.

= 0.6.1 =

The report screen named the filter that puts an agency's own name on a report and left it at that, which makes a feature only its author can use. It now carries the whole recipe — the call to paste into a mu-plugin, and a table of where each of the three keys comes out. Writing that table down turned up a key that was carried everywhere and rendered nowhere; it is rendered now, and the one output that cannot show an image says so instead of pretending.

This affects the paid plans only. Nothing in this build changes.

= 0.6.0 =

Five screens in wp-admin for what the paid plans do: converting a role to a tag, giving a role a parent, bulk tagging, the report with its thirty-day drift, and drift alerts. All of it already existed and all of it was reachable only from WP-CLI — a reasonable interface for somebody who lives in a terminal, and no interface at all for everybody else.

The screens decide nothing themselves. They call what the commands call, so a screen and a terminal cannot disagree about the same site. Two things they do differently on purpose: the code scan that reads every PHP file under wp-content runs when it is asked for rather than on page load, and a bulk run advances one batch per click rather than pretending a web request can walk fifty thousand users.

This affects the paid plans only. Nothing in this build changes.

= 0.5.6 =

The Author URI header pointed at a wordpress.org profile page. It points at davefx.com, which is where the other plugins under this name already point.

= 0.5.5 =

A link, in the description, to the page that says what the paid plans cost. 0.5.4 pointed the Plugin URI header there, which was the right value for that header and does not put a link on this page — the directory does not render it. A line in the description does.

= 0.5.4 =

The Plugin URI header — what this directory shows as the plugin's home page — pointed at a GitHub repository. That repository is generated: it holds the built plugin and is replaced wholesale on every release, so it was never a home page and is a stranger place to send somebody now than it was. It points at the plugin's own page instead.

= 0.5.3 =

The other half of 0.5.2. Unwrapping the paragraphs left the bulleted lists wrapped, because their continuation lines are indented and the pass that fixed the paragraphs mistook that indentation for a code block. Thirteen breaks survived, all inside lists. There is now a test that reads this file and fails if any line continues the one above it, so the next one cannot reach the directory.

= 0.5.2 =

Presentation only, and none of it in the plugin. The readme's paragraphs were hard-wrapped at eighty columns, and wordpress.org keeps every line ending as a line break, so the listing showed text broken mid-sentence wherever a paragraph had been wrapped — and read correctly wherever one happened to have been written as a single long line. They are all single lines now. The listing also has a banner, which it did not before.

= 0.5.1 =

`wp leanroles bulk` could not stop. It ran passes until one reported itself finished, and if a pass ever stopped making progress there was nothing to end the loop — a command that never returns, or a cron worker pinned until the host kills it. It now abandons the run when a pass moves nobody, says which user it stopped at, and leaves the run resumable rather than undoing what it had done.

This affects the paid plans only. Nothing in this build changes.

= 0.5.0 =

`wp leanroles tag export` and `wp leanroles role export` no longer take `--file`. Both print to standard output, so redirect them where you want them: `wp leanroles role export > roles.json`. The plugin now writes to the filesystem nowhere at all.

Every string the plugin ships, including those in the bundled User Tags library, now uses one text domain, so all of them can be translated through translate.wordpress.org. Compiled translations are no longer bundled — the directory serves those, and community translations reach you the moment they are approved rather than the next time this plugin is released.

= 0.4.0 =

**Two primitives the free tier was missing.**

`wp leanroles role update` changes a role's display name and what it grants. Command line only, and that is the product decision rather than an omission: a screen of capability checkboxes would put this in the category of role editors, and this is an auditor. It keeps three things apart that are easy to conflate — granting a capability, denying one, and dropping it altogether — because a denied capability still occupies a row in the option, which is the thing being measured.

`wp leanroles role export` and `import` move a configuration between sites. Not the same as a restore point: a backup comes back to the site it came from, an export leaves, so it records where it came from and when. Protected roles are never touched in either direction, so a file that simply omits `administrator` cannot be a way to delete it.

**Spanish is complete again.** The catalogue had fallen behind the code by about a third.

= 0.3.0 =

**Licensing, through Freemius.** The SDK ships in `libraries/freemius/` and handles the paid plan, licence activation and automatic updates.

It is the only part of the plugin that contacts anything outside your site, and it asks first. The opt-in on activation is skippable, and skipping costs you nothing: the auditor and user tags neither know nor care. What is shared if you do opt in, and what stays optional, is set out under *Licensing* above.

The SDK is required explicitly rather than autoloaded, for the same reason as the User Tags library: Freemius also arbitrates between every copy installed on a site and boots the newest, and an autoloader binding a class to a copy other than the one that won is the failure that pattern exists to avoid.

The plugin's test suite now loads it the way WordPress does, from inside `wp-content/plugins`. Loaded from anywhere else the SDK cannot find the plugin's main file, resolves it to the plugins directory, and warns on every read of the plugin headers.

= 0.2.2 =

Housekeeping in what ships, with no functional change.

The bundled library's `readme.txt` no longer travels in the archive. It is written for the wordpress.org directory, and a second directory readme inside one plugin is something a reviewer has to stop and work out. Its `readme.md`, which documents bundling the library, stays — whoever goes looking in `libraries/user-tags/` wants that one.

The library is 1.3.4, which is called User Tags again. The name had been changed to claim a wordpress.org permalink for it; it is not being listed there separately, so the name was buying nothing.

= 0.2.1 =

**The Users → Tags link works.** The archive published as 0.2.0 carried an earlier build of the bundled library, in which renaming the text domain had swallowed the admin page slug — the two were the same string. The menu item pointed at a page that did not exist, and clicking it said you were not allowed to access it. Nothing was wrong with your permissions.

The library is now 1.3.3, which also means: activated on its own it registers its own screens, so a site can install User Tags without LeanRoles; and the whole plugin clears the wordpress.org Plugin Check. That last one found a handful of things worth fixing here too — a stale `Tested up to`, a hidden file inside the archive, three unescaped integers in the audit's worker-model inputs, and `is_writable()` where core's `wp_is_writable()` belongs.

= 0.2.0 =

**The tag screens moved to the bundled library.** They now sit under **Users → Tags**, which is where an administrator looks for something that belongs to users, rather than under the LeanRoles menu. Behaviour is the same; the code is now shared.

The library is [User Tags](https://github.com/davefx/user-tags), bundled in `libraries/user-tags/` and free for any plugin to adopt. LeanRoles asks it for the screens the same way any other consumer would:

    add_filter( 'user_tags_enable_admin', '__return_true' );

**Spanish translation.** `languages/` carries the `.pot` and `es_ES`, and the plugin loads its own text domain rather than waiting for one to be loaded for it, so the strings arrive whichever way the plugin was installed.

The LeanRoles menu now holds the audit and nothing else.


= 0.1.0 =

First release.

**The auditor.** Strictly read-only, so it can be left on a client site without asking anyone first. It measures rather than estimates:

* Size of the role option taken with `LENGTH()` in the database, not by re-serializing in PHP — the two produce different strings, and the difference is exactly the sort of small dishonesty that gets a performance plugin disbelieved.
* A real `unserialize()` of your own option, timed on your own machine after a warm-up pass.
* Resident footprint measured with the result kept alive, and the ratio of in-memory to on-disk bytes.
* What that costs in concurrent PHP workers, and in object-cache bandwidth, from inputs you can adjust.
* Roles that grant no effective permission, roles nobody holds, roles with identical capability sets, subset relationships, deprecated `level_N` entries, and a conservative lower bound on what inheritance could remove.
* Capabilities it cannot account for — reported as *unrecognised*, never as *orphaned*, because custom code checks capabilities no scanner can see.
* Detection of the `object-cache.php` drop-in, with the findings toned down when the drop-in already compresses or shards the blob.

**User tags.** A label that behaves like a role to the whole of WordPress — it appears in `$user->roles`, answers `current_user_can()`, and `WP_User_Query` finds it — while granting no capability and never being written to the autoloaded role option. Create and edit tags, assign them individually or in bulk from the users list, filter by them, CSV import and export.

The tag engine ships as a standalone library, `libraries/user-tags/`, that any plugin can bundle. See https://github.com/davefx/user-tags

**WP-CLI.**

* `wp leanroles audit` — including `--format=json` for aggregating across sites
* `wp leanroles tag create|delete|list|assign|remove|users|export|import`
* `wp leanroles role delete --reassign=<slug>` with a `--dry-run`
* `wp leanroles backup create|list|restore`

Bulk assignment runs in batches, releases the users it touched, and reports the last id it reached so an interrupted run can be resumed rather than restarted.

**Requirements.** WordPress 5.9+, PHP 7.4+. Multisite aware. No dependencies and no build step.
