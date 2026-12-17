![LightMoving Bulk Tag Manager](./assets/banner-1544x500.png)

# LightMoving Bulk Tag Manager

### Bulk Access Tag Management for Memberium & Keap

**Extend access. Preserve existing permissions.**

![Version](https://img.shields.io/badge/Version-1.3.1-blue)
![WordPress](https://img.shields.io/badge/WordPress-5.8%2B-blue)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-777BB4)
![License](https://img.shields.io/badge/License-GPLv2%2B-green)
![Memberium](https://img.shields.io/badge/Integration-Memberium-blue)
![Keap](https://img.shields.io/badge/Integration-Keap-green)

Developed by **Debo Grim | LightMoving**

---

## Overview

LightMoving Bulk Tag Manager is a dedicated WordPress plugin designed to simplify large-scale page access tag management for websites using Memberium with Keap.

Managing access permissions across hundreds of pages can be time-consuming and complex. LightMoving Bulk Tag Manager provides a centralized interface for discovering pages, previewing access tag changes, applying assignments in bulk, and selectively reversing previous assignments.

Whether you manage an online course, membership website, educational platform, content library, or subscription-based service, LightMoving Bulk Tag Manager helps you extend content access without manually editing individual pages or replacing existing access tags.

The plugin is designed around four principles:

- Simplicity
- Accuracy
- Transparency
- Recoverability

## Key Features

### Flexible Page Selection

Discover and select WordPress pages using three powerful selection methods.

**Numbered Range**

Select pages that follow a sequential slug structure.

For example:

- lesson-1
- lesson-2
- lesson-3
- ...
- lesson-500

Enter a slug prefix, starting number, and ending number to discover the corresponding pages.

**Slug Pattern**

Discover pages using flexible slug matching:

- Starts With
- Contains
- Ends With

Search, filter, and individually select matching pages before proceeding with an assignment.

**Custom Slugs**

Enter an exact list of page slugs, one per line, to target specific pages regardless of their naming structure.

### Preview Before Assignment

Review proposed changes before modifying any page access tags.

The preview identifies:

- Pages found
- Pages ready to tag
- Pages already tagged
- Pages updated
- Pages requiring attention

Each page displays its existing access tags, proposed access tags, and assignment status.

Previewing an assignment does not modify page access settings.

### Bulk Tag Assignment

Assign an existing Keap tag ID to selected WordPress pages through Memberium's page-level access tag settings.

The assignment engine supports:

- Pages with existing access tags
- Pages with multiple access tags
- Pages without existing access tags
- Supported legacy metadata formats
- Large collections of pages

Existing access tags are preserved, and duplicate assignments are prevented.

### First Tag Assignment

Assign access tags to pages that previously had no access tags.

The plugin distinguishes between supported empty metadata and missing metadata, allowing recovery operations to restore the original storage condition when appropriate.

Administrators should verify the resulting Memberium access behavior before applying first tag assignments to large collections of pages.

### Selective Undo

Reverse previous tag assignments without manually editing individual pages.

Recovery options include:

- Undo an entire assignment
- Undo selected pages within an assignment
- Search and filter eligible recovery pages
- Review recovery status
- Preserve unrelated access tags

Recovery safeguards help prevent overwriting unexpected changes made after an assignment.

### Assignment History and Reports

Maintain visibility into previous tag assignment operations.

The reporting interface provides:

- Assignment history
- Assignment results
- Page-level status information
- Recovery records
- CSV exports
- Printable reports
- Archived assignment management

Recovery records are protected against accidental deletion while they remain eligible for recovery.

Administrators can explicitly release recovery protection when those records are no longer required.

### Memberium Compatibility Protection

LightMoving Bulk Tag Manager is specifically designed for Memberium with Keap.

Compatibility and metadata checks help prevent assignments when the required integration or supported metadata conditions are unavailable.

The plugin does not modify unrelated legacy metadata fields.

## Dashboard

The plugin provides a streamlined administrative interface organized into four sections.

| Section | Purpose |
| --- | --- |
| Select Pages | Discover pages and configure a tag assignment. |
| Review | Preview existing and proposed tags before applying changes. |
| Undo Tag Assignments | Reverse complete or selected assignments. |
| Assignment Reports | Review, export, and manage assignment records. |

## Requirements

| Component | Requirement |
| --- | --- |
| WordPress | 5.8 or higher |
| Tested up to | WordPress 7.2 |
| PHP | 7.4 or higher |
| Membership integration | Memberium for Keap |
| Permissions | WordPress administrator access |
| License | GPLv2 or later |

An active, compatible Memberium installation is required for access tag assignments.

No additional LightMoving plugins are required.

## Installation

### Install from GitHub

1. Download the latest plugin ZIP from the Releases section of this repository.
2. Sign in to your WordPress administration dashboard.
3. Navigate to Plugins → Add New Plugin.
4. Select Upload Plugin.
5. Upload the LightMoving Bulk Tag Manager ZIP file.
6. Click Install Now.
7. Activate the plugin.
8. Open the plugin dashboard using the Tag Tool link in the WordPress Plugins screen.

### Manual Installation

1. Download and extract the plugin ZIP.
2. Upload the `lightmoving-bulk-tag-manager` directory to `/wp-content/plugins/`.
3. Activate LightMoving Bulk Tag Manager through the WordPress Plugins screen.
4. Open the plugin dashboard.

## Getting Started

### Assigning Access Tags

1. Open LightMoving Bulk Tag Manager.
2. Choose a page selection method.
3. Discover or enter the pages you want to update.
4. Enter the existing Keap tag ID you wish to assign.
5. Click Scan & Preview.
6. Review the existing and proposed access tags.
7. Confirm that the preview is correct.
8. Apply the assignment.
9. Review the assignment results.

For new access configurations, begin with a small selection of representative pages and verify the results in the native Memberium page editor.

Test actual access using appropriate non-administrator member accounts before extending the assignment to a larger collection.

### Undoing an Assignment

1. Open Undo Tag Assignments.
2. Select the assignment you wish to recover.
3. Choose the entire assignment or individual eligible pages.
4. Review the selected recovery operation.
5. Confirm the undo operation.
6. Review the recovery results.

## Example Use Cases

### Online Courses

Extend access to hundreds of course lessons by assigning an additional membership access tag while preserving existing lesson-specific tags.

### Membership Libraries

Provide an additional membership group with access to an existing content library without replacing its original access tags.

### Educational Platforms

Manage access across structured collections of educational pages using numbered ranges or slug patterns.

### Subscription Websites

Extend access to selected content for new subscription offerings while retaining existing page-level access configurations.

### Website Administration

Reduce repetitive manual editing when managing large collections of Memberium-protected pages.

## Data Integrity and Recovery

LightMoving Bulk Tag Manager is designed to make targeted changes to Memberium's page-level access tag metadata.

The plugin is designed to preserve:

- Existing access tags
- Membership-level settings
- AND access tag requirements
- Contact ID requirements
- Prohibited access settings
- Page content
- Page builder layouts
- Unrelated WordPress metadata

Assignment records provide the information needed to support controlled recovery operations.

The plugin checks supported metadata conditions and uses recovery safeguards to help avoid overwriting unexpected changes.

Although the plugin preserves unrelated access settings, adding or removing an access tag can change who is permitted to view a page.

Always verify that the resulting access behavior matches your intended membership configuration.

A current website and database backup is recommended before performing large-scale assignments.

## Technical Architecture

LightMoving Bulk Tag Manager operates within the WordPress administration environment and integrates with Memberium's existing page access metadata.

The architecture includes:

- WordPress-native administrative integration
- Administrator authorization checks
- Nonce verification
- Request sanitization and validation
- Page discovery and selection
- Metadata compatibility inspection
- Assignment previews
- Controlled metadata updates
- Duplicate assignment prevention
- Recovery state verification
- Assignment history and reporting

The primary Memberium metadata field used for supported page access tag assignments is:

`_is4wp_access_tags`

The plugin does not require a separate Keap API connection to perform these local WordPress page metadata assignments.

It does not create Keap tags or assign tags directly to Keap contacts.

## Privacy

LightMoving Bulk Tag Manager performs its page access tag management operations within the WordPress installation.

Assignment and recovery records are maintained within WordPress to support reporting and recovery functionality.

These records may contain page identifiers, page slugs, tag IDs, assignment results, and recovery information.

Administrators should manage exported reports and recovery records according to their organization's data retention and privacy requirements.

## Frequently Asked Questions

### Does this plugin require Memberium?

Yes. LightMoving Bulk Tag Manager is specifically designed for websites using Memberium with Keap.

### Does this plugin create new Keap tags?

No. Enter an existing Keap tag ID to assign that tag to selected WordPress pages through Memberium's access settings.

### Does it assign tags to Keap contacts?

No. The plugin manages WordPress page-level Memberium access tags. It does not modify Keap contact records.

### Does it manage ordinary WordPress post tags?

No. Memberium access tags are different from native WordPress content tags and taxonomies.

### Can I assign a tag to hundreds of pages?

Yes. The plugin is designed for large-scale page access tag management.

During development, the assignment workflow was successfully used to manage access tags across 707 production pages.

Performance may vary depending on hosting resources, database size, and website configuration.

### Will existing access tags be replaced?

No. The assignment engine is designed to append the requested tag while preserving existing supported access tags.

### Can I assign tags to pages that currently have no tags?

Yes. The plugin supports first tag assignments on pages with supported empty or missing access tag metadata.

### Can I undo only part of an assignment?

Yes. Selective undo allows administrators to recover individual eligible pages without reversing the entire assignment.

### What happens if a page already contains the requested tag?

The page is identified as already tagged, preventing duplicate assignments.

### What happens if unsupported metadata is detected?

The page is identified as requiring attention and is excluded from eligible assignments until the issue is resolved.

### Will this plugin modify my Elementor or Divi layouts?

The plugin is designed to update supported Memberium access tag metadata rather than page content or page builder layouts.

### Does adding a tag guarantee access to a page?

No. Actual access is determined by Memberium's complete access configuration, including membership levels, other tag requirements, and applicable restrictions.

Always verify the resulting access behavior with an appropriate member account.

### Is this an official Memberium or Keap plugin?

No. LightMoving Bulk Tag Manager is independently developed by Debo Grim under the LightMoving brand.

## Development Philosophy

LightMoving develops software that makes complex work simple.

LightMoving Bulk Tag Manager was created to solve a real-world administrative challenge: managing access across large collections of membership content without repetitive manual editing or unnecessary disruption to existing configurations.

The plugin emphasizes practical functionality, a clean administrative experience, transparent operations, and responsible recovery controls.

## Changelog

### 1.3.1 — Initial Public Release

- Flexible page discovery through numbered ranges, slug patterns, and custom slugs.
- Bulk Memberium access tag assignments.
- Support for pages with and without existing access tags.
- Existing tag preservation and duplicate prevention.
- Assignment previews and metadata compatibility checks.
- Complete and selective assignment recovery.
- Protected recovery records.
- Assignment history and reporting.
- CSV exports and printable reports.
- Memberium compatibility protection.
- Streamlined administrative dashboard.
- WordPress security and coding standards refinements.
- Public documentation and GPL licensing.

## Support and Feedback

For bug reports, feature requests, or technical feedback, please use the Issues section of this GitHub repository.

When reporting an issue, please include:

- WordPress version
- PHP version
- Memberium version
- LightMoving Bulk Tag Manager version
- A description of the issue
- Steps to reproduce the issue
- Relevant screenshots, if available

Please remove private membership information, credentials, personal data, and other sensitive information before submitting diagnostic reports or screenshots.

## Contributing

Feedback, suggestions, and contributions are welcome.

Please open an issue before proposing substantial architectural changes so that improvements can be evaluated against the plugin's compatibility, security, and data integrity requirements.

## License

LightMoving Bulk Tag Manager is released under the GNU General Public License, version 2 or later.

https://www.gnu.org/licenses/gpl-2.0.html

Copyright © 2026 Debo Grim — LightMoving.

## Trademark and Affiliation Notice

WordPress, Memberium, Keap, and other product names referenced in this documentation belong to their respective owners.

LightMoving Bulk Tag Manager is an independent third-party integration and is not affiliated with, endorsed by, or sponsored by Memberium or Keap.

References to these products are provided solely to identify the intended compatibility and integration.

---

## Author

**Debo Grim**

Developer & Creator — LightMoving

WordPress.org Contributor: **angelsrock**

GitHub: [LightMoving](https://github.com/LightMoving)

---

**LightMoving**

*Building software that makes complex work simple.*
