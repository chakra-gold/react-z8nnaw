# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2020-02-05]

### Changed

- Small cleanup in `src/App.js`.

## [2020-02-03]

### Added

- Create React App setup (React 16, `react-scripts` 3.3) replacing the initial StackBlitz files.
- `App` loads the people list from the Star Wars API and sorts it by name; `Person` and `Dropdown` components show
  the list and let each entry be removed.
- Test that 10 `Person` components render (`src/App.test.js`).

### Changed

- The request goes straight to the API; the `http-proxy-middleware` setup in `src/setupProxy.js` was commented out.
