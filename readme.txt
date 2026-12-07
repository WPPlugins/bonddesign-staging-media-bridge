=== Bonddesign Staging Media Bridge ===
Contributors: bonddesign
Tags: media, uploads, staging, development, images
Requires at least: 6.5
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Use production media on staging. Keep local thumbnails and load missing image sizes from your source site.

== Description ==

Clone your WordPress database and start editing with the images already in your Media Library. Point staging at the source uploads directory and choose which files to keep local.

**Keep the sizes you have.** If a thumbnail exists on staging but its full-size original is only on production, the thumbnail stays local and the original loads from production. Each responsive image candidate is checked separately, so the browser can still choose the right size for the screen.

**Preview media where you use it.** The same rules apply to the Media Library picker, rendered blocks, post content, text widgets and attachment URLs returned by the REST API. Existing uploads links in rendered content are mapped as the page is displayed.

**Choose a policy for each environment.** Prefer local files on a designer's staging site, or point all eligible display URLs at the source for a disposable preview. New uploads are written locally in both modes. In remote-only mode, the source must also have the file for its URL to work.

== Installation ==

1. Upload the `bonddesign-staging-media-bridge` directory to `/wp-content/plugins/` or install the ZIP through the Plugins screen.
2. Activate the plugin.
3. Go to Settings → Remote Uploads.
4. Enter the full URL of the source site's uploads directory, such as `https://example.com/wp-content/uploads`.
5. Enable remote uploads, choose a delivery mode, and save.

The cloned database must include attachment records and metadata. This plugin does not copy files or recreate missing database records.

== Configuration ==

These constants in `wp-config.php` override the corresponding settings saved in the database:

`REMOTE_MEDIA_BRIDGE_ENABLED` (boolean)
`REMOTE_MEDIA_BRIDGE_URL` (uploads base URL)
`REMOTE_MEDIA_BRIDGE_PREFER_LOCAL` (boolean; false sends every uploads URL to the remote source)

== Remote uploads ==

When enabled, the visitor's browser requests media from the uploads server configured by the site administrator. That server receives normal media requests, including the visitor's IP address and the requested file path. The destination and its privacy policy depend on the server you choose. No remote service or account is required while the plugin is disabled.

== Supported output ==

Attachment URLs, image sources and responsive srcsets, media library/editor responses, rendered content and blocks, widgets, and REST attachment responses.

URLs outside the current site's uploads path are left unchanged. Local uploads remain enabled.

== Frequently Asked Questions ==

= Does this copy media to the local site? =

No. Existing local files can be used when present. Missing files are requested from the configured remote URL by the visitor's browser.

= Are new uploads sent to the remote site? =

No. New uploads continue to use the local site's normal WordPress upload handling.

= Does the plugin check whether each remote file exists? =

No. It does not make remote existence requests. Verify the configured URL points to the source site's uploads directory.

== Upgrade Notice ==

= 1.0.1 =
Initial WordPress.org release package.
