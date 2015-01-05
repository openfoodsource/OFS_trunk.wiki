This wiki page is to keep track of the design specs for better integrating Open Food Source (OFS) with Wordpress.org (WP.org)

# Purpose
_Why do we want to integrate OFS and WP.org?_
So that together OFS and WP.org behave more as one website:
* Save time integrating OFS theming with WP.org-based websites
* Make it easier to (or even automate) keep the website (both WP.org and OFS) up-to-date and in-sync
 * Sync changes in site menus or headers, font styles and color schemes
* Integrate user logins and permissions (e.g., a single sign on), so that signing into wp.org also signs users into OFS and vice-versa.
  * OFS admins also have WP.org admin status
  * OFS customers have minimal WP.org (e.g, author) status by default, with the possibility of upgrading volunteer roles
  * Creating an OFS account also creates a WP.org account (currently)
* Make it easier for users to log in to OFS directly from the food hub's WP.org homepage
* Dynamically display current and future OFS order cycle information on the WP.org homepage

# Strategies
_Principles or proposals for how to accomplish the bullet points stated in the Purpose._
* Bridge between WP.org and OFS
  * Single WP.org-plugin (people install the plugin and choose which features they want to activate)
  * Various WP.org plugins (people install the plugins whose features they want)
* Develop OFS itself as a WP.org plugin
  * what sort of development work would this take? would it require forking and maintaining two different codebases in sync?
  * can we find an example of another project that uses this strategy (e.g., a separate piece of web-based software that also operates within WP.org as as plugin)?
* Either OFS pulls info from WP.org or WP.org pulls info from OFS
* Google calendar or OFS internal calendar widget feed

# Solutions
_These are the finished integration projects we've decided to develop_