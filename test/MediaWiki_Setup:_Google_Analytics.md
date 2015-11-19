---
title: MediaWiki Setup: Google Analytics
permalink: /MediaWiki_Setup:_Google_Analytics/
---

Google Analytics Integration
----------------------------

You'll need to install the [Google Analytics Integration extension](https://www.mediawiki.org/wiki/Extension:Google_Analytics_Integration).

You'll also need to add something like this to your Local_Settings.php:

1.  1.

2.  1.  Google Analytics Setup \#\#\#
        1.  1.

require_once "\$IP/extensions/googleAnalytics/googleAnalytics.php"; // Replace xxxxxxx-x with YOUR GoogleAnalytics UA number \$wgGoogleAnalyticsAccount = "UA-xxxxxxx-x"; // Optional Variables (both default to true)

1.  \$wgGoogleAnalyticsIgnoreSysops = false;
2.  \$wgGoogleAnalyticsIgnoreBots = false;

// If you use AdSense as well and have linked your accounts, set this to true t\$ \$wgGoogleAnalyticsAddASAC = false;

[Category:Wiki Setup](/Category:Wiki_Setup "wikilink")
