=== Download Attachments ===
Contributors: dfactory
Donate link: http://www.dfactory.co/
Tags: attachment, attachments, file, files, download, downloads, upload, doc, document, documents, monitor, manager
Requires at least: 6.3
Requires PHP: 7.3
Tested up to: 7.2
Stable tag: 1.4.2
License: MIT License
License URI: http://opensource.org/licenses/MIT

Download Attachments is a new approach to managing downloads in WordPress. It allows you to easily add and display download links in any post or page.

== Description ==

[Download Attachments](http://www.dfactory.co/products/download-attachments/) is a new approach to managing downloads in WordPress. Instead of bloated interface it enables simple, drag & drop and AJAX driven metabox where you can insert and manage your Media Library files and automatically or manually display them after, before or inside posts content.

For more information, check out plugin page at [dFactory](http://www.dfactory.co/) site.

= Features include: =

* Automatic or manual download links display
* Select post types where Download Attachments should be used
* Select list, table or sortable, dynamic table display style
* Downloads count
* Advanced attachments sorting
* Most Downloaded Attachments widget
* Drag & drop files ordering
* Based on Media Library attachments
* Easy customisation of Frontend & Backend display
* Pretty URLs for download links
* Encrypt URLs by default
* Customizable tamplates engine
* Custom download slug
* Custom permission for metabox display
* Option to exclude selected attachments from display
* Option to select from all Media Library files or only those attached to a post
* 2 shortcodes
* 5 functions and multiple filter hooks for developers
* Option to use attachment caption and/or description for download links description
* Compatible with WPML & Polylang
* .pot file for translations included

= Get involved =

Feel free to contribute to the source code on the [dFactory GitHub Repository](https://github.com/dfactoryplugins).

== Installation ==

1. Install Download Attachments either via the WordPress.org plugin directory, or by uploading the files to your server
2. Activate the plugin through the 'Plugins' menu in WordPress
3. Go to the Download Attachments settings under News menu and set your desired options.

== Frequently Asked Questions ==

= How do I add files to a post or page? =

Edit the post and use the Attachments box on the edit screen. Click "Add new attachment", select or upload files in the Media Library window, drag rows to change their order, then click Save in the box or update the post. The box is shown for the post types selected in Settings > Attachments > General > Supported Post Types (posts and pages by default) and to users whose role is allowed in the User Roles setting.

= Where are the download links displayed? =

By default the download list is added after the content on single views of supported post types. Use Settings > Attachments > Display > Display Position to show it before the content instead, or choose "Show manually" and place it yourself with a shortcode, the widget or the `da_display_download_attachments()` function.

= How do I use the shortcodes? =

`[download-attachments]` displays the attachments of the current post. Use `post_id` to show another post's attachments, `include` or `exclude` with comma-separated attachment IDs to filter the list, and `title` to change the heading.

`[download-attachment id="123"]` displays a single download link, with optional `title` and `class` attributes. It outputs nothing unless the attachment is available for download, so the file must be added to a published post in the Attachments box and not excluded there. In the classic editor, the "Insert download link" toolbar button can insert this shortcode for you.

= Can I display files as a table or in a widget? =

Yes. Settings > Attachments > Display > Display Style offers List, Table and Dynamic Table (a searchable, sortable and paginated table built on DataTables). The `[download-attachments]` shortcode also accepts `style="list"`, `style="table"` or `style="dynatable"`. The Attachments widget lists files attached to the current post or to all posts and can be ordered by downloads count, for example to show your most downloaded files.

= What is the difference between Force download and Redirect to file? =

With Force download, the plugin sends the file through PHP so the browser downloads it. With Redirect to file, the visitor is sent to the file's Media Library URL, and the Redirect Target setting controls whether it opens in the same tab or a new one. Both methods increase the download count. Redirect to file shows visitors the direct file URL.

= How do download URLs, Pretty URLs and Encrypt URLs work? =

By default, download links point to the plugin's download handler with an attachment identifier in the query string. With Pretty URLs enabled, links use the format `/download-attachment/ID`, and you can change the slug under Settings > Attachments > General. Pretty URLs require working WordPress rewrite rules; check the site's permalink settings if they do not resolve. Encrypt URLs is enabled by default and replaces the plain attachment ID in the link with an encrypted value. It obscures the ID but does not make the file private.

= How are downloads counted? =

DA increments the count when its download handler accepts a request, using either download method. Opening the Media Library file URL directly is not counted, and repeated requests by the same visitor are counted each time. Users who can edit an attachment can change its count on the attachment edit screen or in the Media Library modal. When enabled, Restrict Edit limits count changes to administrators by default. Reset Count on the General tab resets the count for every attachment. The Downloads Count option on the Admin tab shows the count as a sortable Media Library column.

= How do I hide a file without removing it? =

Tick Exclude for that file in the post's Attachments box and save. Excluded files are not listed for that post, and the `include` shortcode attribute cannot bring them back. Their Download Attachments links stop working unless the same file is also added, without Exclude, to another published post. The `exclude` shortcode attribute only hides files from that one list and does not block downloads. Removing a file from the Attachments box does not delete it from the Media Library.

= Does this plugin make Media Library files private? =

No. The plugin checks access to its download links, but WordPress upload URLs may still be directly accessible. Use protected file storage when the file itself must be confidential. A DA download link requires a publicly available Media Library attachment and an eligible, non-excluded relationship to a published post. An attachment originally uploaded to a draft, private, or password-protected post is unavailable through DA until that post is publicly accessible.

== Screenshots ==

1. screenshot-1.png
2. screenshot-2.png
3. screenshot-3.png

== Changelog ==

= 1.4.2 =
* Security: Check post visibility before showing attachment metadata through shortcodes and filter aggregate widget lists to downloadable files.
* Security: Reject private Media Library files and files from inaccessible other posts when adding attachments, and deny downloads when the file or its original parent is not publicly accessible.
* Security: Require target-post edit permission for AJAX saves and a nonce for regular metabox saves; prevent denied saves from changing attachment relationships.
* Security: Keep excluded files hidden even when a shortcode includes them, and do not expose unavailable file titles through the single-file shortcode.
* Security: Keep force-download and redirect responses non-cacheable.
* Fix: Allow files uploaded to the same draft post to be attached while blocking their download until publication; preserve hidden attachment relationships and order during saves.
* Fix: Search past ineligible files for widget lists with a bounded scan and show attachment save errors in the post editor.
* Tweak: Update JavaScript build and lint dependencies.

= 1.4.1 =
* Security: Block direct downloads for attachments whose parent post is password protected unless the post password has been validated.

= 1.4.0 =
* New: Modernize the admin settings UI and refined settings screen structure.
* Tweak: Upgrade bundled DataTables assets to 2.3.7 with compatibility fixes.
* Tweak: Improve inline documentation in JavaScript source files.
* Tweak: Improved internal build workflow.

= 1.3.2 =
* Security: Serve downloads only for files attached and not marked as excluded.
* Security: Encrypted download URLs are enabled by default to reduce enumeration risks.

= 1.3.1 =
* Fix: Potential security issue

= 1.3 =
* New: DataTables implementation
* New: PHP 7.x and 8.x compatibility
* New: Wordpress 6.x compatibility
* Fix: Improved data sanitization and validation
* Fix: Downloading files with pretty urls

= 1.2.24 =
* New: Link target option for "Redirect to file" method
* Fix: Invalid attachments link attributes
* Fix: Shortcode positioning broken
* Tweak: Improved protected posts support
* Tweak: Elementor compatibility improvement

= 1.2.23 =
* Fix: Hide widget if no attachments found

= 1.2.22 =
* Fix: Attachment disappearing on autosave

= 1.2.21 =
* Fix: Attachment disappearing form the backend and frontend
* Fix: Attachment title not visible in admin interface
* Fix: Exclude / include shortcode paramaters not working

= 1.2.20 =
* Fix: Fatal error on da_get_download_attachment function call
* Tweak: Style none for attachments list display

= 1.2.19 =
* New: Dynamic, sortable table display mode
* New: Templates engine for the attachment display
* New: Option to edit attachment downloads count
* New: Attachments widget redesign
* Fix: 404 error with pretty urls enabled
* Tweak: Stronger openssl url encryption method

= 1.2.18 =
* Fix: Undefined encrypt_urls variable notice
* Tweak: Added plugin documentation link

= 1.2.17 =
* New: Encrypt URL's option
* Fix: Missing docx and xlsx file icons
* Tweak: Revamped admin inteface

= 1.2.16 =
* New: Most Downloaded Attachments widget

= 1.2.15 =
* Tweak: Removed local translation files in favor of WP repository translations.

= 1.2.14 =
* Fix: TinyMCE editor broken on post types
* Fix: Attachments not displayed outside of the loop

= 1.2.13 =
* New: Insert download attachment link TinyMCE editor button
* Fix: Attached to a post option not working properly
* Fix: Switched from wp_upload_dir() url to baseurl for redirect method

= 1.2.12 =
* New: Option to select download method - force download or redirect to file

= 1.2.11 =
* Tweak: More flexible way of including wp-load.php

= 1.2.10 =
* New: Czech translation, thanks to Martin Kokes

= 1.2.9 =
* New: Romanian translation, thanks to Andrei Gabriel Grimpels
* Fix: Pretty URL 404 issue for wp installed in a separate folder - switched from site_url() to home_url()

= 1.2.8 =
* New: Swedish translation, thanks to [Daniel Storgards](www.danielstorgards.com)

= 1.2.7 =
* New: Finnish translation, thanks to [Daniel Storgards](www.danielstorgards.com)

= 1.2.6 =
* Fix: Download issues with pretty urls disabled

= 1.2.5 =
* New: Italian translation, thanks to Enzo Costantini

= 1.2.4 =
* New: da_get_download_attachment() function, to get complete single attachment data

= 1.2.3 =
* Tweak: Option to pass post_id parameter to [download-attachments] shortcode

= 1.2.2 =
* New: Hungarian translation, thanks to Meszaros Tamas
* Tweak: Uploaded files are now attached to a post

= 1.2.1 =
* New: French translation, thanks to Jean-Philippe Gurecki
* Fix: Attachment title display html fix
* Fix: Undefined notice index in admin and frontend

= 1.2.0 =
* New: Select list or table display style
* New: Option to display attached file index

= 1.1.2 =
* New: Option to donate this plugin :)

= 1.1.1 =
* New: German translation, thanks to [Sascha Brendel](http://sascha-brendel.de/blog/)

= 1.1.0 =
* New: Advanced attachments sorting - sponsored by [Capitol City Janitorial](http://www.ccjanitorial.com/)
* New: Option to exclude selected attachments from display - sponsored by [Capitol City Janitorial](http://www.ccjanitorial.com/)
* Tweak: UI adjusted to native WP interface

= 1.0.10 =
* Fix: Important attachments query optimization and general plugin performance, especially on sites with large number of attachments

= 1.0.9 =
* Tweak: Removed shop_order from default post types support
* Tweak: Confirmed WordPress 3.9 compatibility

= 1.0.8 =
* New: Dutch translation, thanks to [Sebas Blom](http://www.basbva.nl/)
* Tweak: Changed default attachment editing option to modal

= 1.0.7 =
* Tweak: UI improvements for WordPress 3.8

= 1.0.6 =
* New: Spanish translation, thanks to Cristian Sierra

= 1.0.5 =
* New: Danish translation, thanks to Martin Schulze

= 1.0.4 =
* New: Russian translation, thanks to Semion Zuev
* Tweak: Greek translation updated

= 1.0.3 =
* Fix: Include & exclude attributes not working for download-attachments shortcode

= 1.0.2 =
* New: Greek translation, thanks to vas gargan
* Fix: Attachments box cutsom title not working
* Tweak: Added file type classes for attachments list

= 1.0.0 =
Initial release

== Upgrade Notice ==

= 1.4.2 =
* Security update for attachment visibility, downloads, and editor permissions. Existing download links may stop working if their files were uploaded to posts that visitors cannot access. Direct Media Library URLs may still be reachable.
