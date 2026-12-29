# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no tags or releases, so entries are grouped
by date.

## [2023-09-28]

### Changed

- Improvements and fixes to the example (three commits).
- README with the online demo link and run instructions.

## [2023-09-27]

### Added

- Initial commit (README, `.gitignore` and LICENSE).
- Express server (`index.js`) with the `/date`, `/lotr`, `/prompt`, `/color` and `/new-content` routes, and the
  HTMX page in `public/index.html` that refreshes each block on its own interval.

### Removed

- The LICENSE file, in the same commit that added the code (`package.json` still declares MIT).
