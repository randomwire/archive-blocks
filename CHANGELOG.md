# Changelog

## 1.9.0 - Unreleased

- Removed the `/random` permalink. WordPress 7.2 includes a built-in `/random/` redirect that does the same job. On WordPress versions before 7.2, `/random` no longer works.
- The old `/random` rewrite rule is cleared automatically after updating (plugin updates don't run activation hooks).
- Tested with WordPress 7.2.

## 1.8.2 - 2026-12-05

- Updated the bundled Plugin Update Checker library to 6.0 (newer Markdown parser for release notes, a security precaution).
- Tested with WordPress 7.1.
- Packaging uses the current shared build script.

## 1.8.1 - 2026-05-30

- Added GitHub-based automatic updates via Plugin Update Checker

## 1.8.0 - 2026-02-27

- Added `/random` permalink that 302-redirects to a random published post
- Rewrite rules flushed automatically on plugin activation/deactivation

## 1.7.0 - 2026-02-27

- Added Popular Posts block powered by Jetpack Stats view data
- Configurable post count (1–100), time period (7/30/365 days or all time), and popular vs random ordering
- Post ID exclusion setting for Popular Posts block

## 1.6.0 - 2026-01-28

- Added Category Nav Buttons block for displaying categories as filter buttons
- Active category buttons use filled style, inactive use outline style
- Fixed deprecation warnings in all blocks for WordPress 6.7+ compatibility

## 1.0.0 - 2026-01-23

- Initial public release
- Monthly Archives block with three display styles (abbreviation, initial, numeric)
- On This Day block for historical posts
- Popular Terms block for categories and tags
- Show yearly post counts option
- Configurable month divider
- Caching for improved performance
- Translation ready
