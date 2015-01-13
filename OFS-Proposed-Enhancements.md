The following list of enhancements is planned for development. These will be pulled into "issues" as they become close enough to assign to a particular release candidate, but are listed here for discussion and to keep the "issues" list relatively clean.

Please link to individual pages for discussion of implementation details. Add content on those pages  (or edit if just to make clarification) to carry on the discussion.


### PRODUCER FOCUS
+ Abstract producer information form(s)
+ Processing facility information for products
+ Improve producer product sort order
+ Producer site selection (NCDC)
+ Larger image size limit (CLFC)
+ Revise product version control
+ Improve product-edit screen to show live display
+ Extend products to multiple categories
+ Extend products to combination orders
+ More options for labels
+ Product order min/max settings
+ Transition producer inventory to resemble basket ordering for incrementing and decrementing the quantities
+ Generalize categories and subcategories to an arbitrary hierarchy
+ Need to generalize producers_pending.php

### CONSUMER FOCUS
+ Provide customizable email notification messages
+ Product ratings
+ Create ordering progress widget
+ Debug and integrate checkout process
+ Allow direct quantity input when ordering
+ Improve mobile interface
+ Ingredient lists for products
+ Create similar - products widget
+ Generate member-controllable email filters and integrate with software
+ Front end for producer availability (NCDC)
+ Create email form for member communications
+ Add direct quantity selection to shopping cart and integrate with basket opening

### INSTITUTION FOCUS
+ Customer-driven bidding (CLFC, NFC)
+ [[Limit order cycles by auth_type|Limit-Order-Cycle-By-Auth-Type]], e.g. customer, institution, etc (NFC)

### ADMIN FOCUS
+ Front-end for pickup site changes
+ Site version history (for many aspects of record-keeping)
+ Create front end for editing "how-heard" options
+ Create front end for editing membership types
+ Move or combine member data
+ Record "how-heard" info in database
+ Update membership functions to include all member fields
+ Set up charge-by-distance functionality
+ Add notifications for changed products
+ Improve select paginator on member admin pages
+ Improve admin permission options

### SOFTWARE FOCUS
+ Create user documentation
+ Create developer documentation and coding style-guide
+ Revamp ledger for time-dependent queries with replaced_by consideration
+ Convert from HTMLDoc for PDF output (KnowThyFood)
+ Abstract fees as configurable modules
+ Update database queries
+ Set up installation process
+ Set up update and upgrade process
+ Fix problem causing ledger adjustments to enter two consecutive rows -- the second replacing the first.
+ Set up template for simple_modal headers and footers
+ Set up template for non-skinned pages
+ Add salt to password process
+ Incorporate password strength-checker (See http://rumkin.com/tools/password/passchk.php)

### REPORTING
+ Tax reports
+ Report on item availability vs purchases
+ Create scheduling calendar widget
+ Logistics food miles

### COLLABORATION
+ Connect sister sites for mutual sales/purchases
+ Demo site and ad hoc producer site
+ POS interface

### BUGS AND UI
+ Hide zero and negative inventory (CLFC)
+ Restrict producers from processing items until checked out
+ Group products by size for more compact display of multiple size options
+ Correct change to archived making products disappear from producer lists
+ Remove retail price display from product edit
+ Revise or debug problem with after-cycle modifications
+ Remove meat weight type from product requirements (CLFC)
+ Bug fix multiple producers on edit member form
+ Report on member cash payments (CLFC)
+ Remove invoices from web path and/or protect them
+ Prevent addition of multiple versions of same product to customer baskets