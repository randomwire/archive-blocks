# Archive Blocks

Gutenberg blocks for displaying post archives in a simple format.

## Blocks Included

- **Monthly Archives** - Display posts grouped by month in a compact format
- **On This Day** - Show posts published on this day in previous years
- **Popular Terms** - Display your most-used categories or tags
- **Category Nav Buttons** - Display categories as filter buttons linking to archive pages
- **Popular Posts** - Display top posts by views using Jetpack Stats data

Earlier versions (1.8.x) also provided a `/random` permalink. It was removed in 1.9.0 because WordPress 7.2 has a built-in `/random/` redirect.

## Requirements

- WordPress 6.0+
- PHP 7.4+

## Development

This plugin uses @wordpress/scripts for building:

```bash
npm install
npm run build
```

For development with hot reload:

```bash
npm run start
```

## Installation

See [readme.txt](readme.txt) for user installation instructions.

## License

GPL-2.0-or-later
