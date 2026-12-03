# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Added

### Changed

### Fixed

- Keep the first-time profile wizard open when clicking outside it or pressing Escape [#833](https://github.com/azavea/echo-locator/pull/833)

### Removed


## [3.0.0] - 2026-06-01

### Added

- Update map style and legend [#710](https://github.com/azavea/echo-locator/pull/710)
- Add frontend component library ADR [#614](https://github.com/azavea/echo-locator/pull/614)
- Add `./scripts/ecs-shell <env>` script [#626](https://github.com/azavea/echo-locator/pull/626)
- Bootstrap new frontend and remove old frontend [#666](https://github.com/azavea/echo-locator/pull/666)
- Add Tailwind CSS theme [#667](https://github.com/azavea/echo-locator/pull/667)
- Add a styled Button component [#667](https://github.com/azavea/echo-locator/pull/667)
- Add a styled Button Group component [#668](https://github.com/azavea/echo-locator/pull/668)
- Add user profile subheader components [#668](https://github.com/azavea/echo-locator/pull/668)
- Add mobile translations subheader component [#672](https://github.com/azavea/echo-locator/pull/672)
- Add data fixture and update scripts [#673](https://github.com/azavea/echo-locator/pull/673)
- Add responsive menu component [#674](https://github.com/azavea/echo-locator/pull/674) [#682](https://github.com/azavea/echo-locator/pull/682)
- Add bar charts: Neighborhood Criteria and Commute Time [#675](https://github.com/azavea/echo-locator/pull/675)
- Add Neighborhood Card [#678](https://github.com/azavea/echo-locator/pull/678)
- Add input components: Text, Number, Checkbox, Slider [#677](https://github.com/azavea/echo-locator/pull/677)
- Add static translations support [#679](https://github.com/azavea/echo-locator/pull/679)
- Add initial neighborhoods redux state [#686](https://github.com/azavea/echo-locator/pull/686)
- Add modal dialog component [#682](https://github.com/azavea/echo-locator/pull/682)
- Add state management migrate ADR [#685](https://github.com/azavea/echo-locator/pull/685)
- Add discover page component structures [#687](https://github.com/azavea/echo-locator/pull/687)
- Bootstrap map component [#688](https://github.com/azavea/echo-locator/pull/688)
- Migrate route and travel time logic [#693](https://github.com/azavea/echo-locator/pull/693)
- Add neighborhood ranking logic [#694](https://github.com/azavea/echo-locator/pull/694)
- Add initial map styling and interactions [#690](https://github.com/azavea/echo-locator/pull/690)
- Add formatted ranking lists to state [#698](https://github.com/azavea/echo-locator/pull/698)
- Hook up ranked lists to map and list UI [#704](https://github.com/azavea/echo-locator/pull/704)
- Add region field to neighborhood [#709](https://github.com/azavea/echo-locator/pull/709)
- Add neighborhood detail modal [#722](https://github.com/azavea/echo-locator/pull/722)
- Add frontend sign in page and authentication workflows [#723](https://github.com/azavea/echo-locator/pull/723)
- Add a wizard component [#725](https://github.com/azavea/echo-locator/pull/725)
- Add Your Trips section and commute maps [#724](https://github.com/azavea/echo-locator/pull/724)
- Add transit trip directions overlay [#726](https://github.com/azavea/echo-locator/pull/726)
- Add user profile wizard [#729](https://github.com/azavea/echo-locator/pull/729) [#737](https://github.com/azavea/echo-locator/pull/737)
- Add top 10 tour [#730](https://github.com/azavea/echo-locator/pull/730)
- Add neighborhood detail preview cards to Discover page [#741](https://github.com/azavea/echo-locator/pull/741)
- Add base Trips Wizard [#740](https://github.com/azavea/echo-locator/pull/740)
- Add neighborhood list display filters [#738](https://github.com/azavea/echo-locator/pull/738)
- Add address autocomplete and handle invalid destinations [#742](https://github.com/azavea/echo-locator/pull/742)
- Add edit trip modal [#744](https://github.com/azavea/echo-locator/pull/744)
- Add neighborhood search [#743](https://github.com/azavea/echo-locator/pull/743)
- Enable profile/trip wizards edit mode [#745](https://github.com/azavea/echo-locator/pull/745)
- Add Favorites page [#765](https://github.com/azavea/echo-locator/pull/765)
- Add conditional school choice link [#775](https://github.com/azavea/echo-locator/pull/775)
- Add client feedback copy updates [#793](https://github.com/azavea/echo-locator/pull/793)
- Add transit routing architecture ADR [#804](https://github.com/azavea/echo-locator/pull/804)
- Add neighborhood csv submission instructions [#801](https://github.com/azavea/echo-locator/pull/801)
- Add Spanish and Mandarin translations [#807](https://github.com/azavea/echo-locator/pull/807)
- Add final Spanish and Mandarin translations [#807](https://github.com/azavea/echo-locator/pull/822)

### Changed

- Update docker container infra and STRTA [#604](https://github.com/azavea/echo-locator/pull/604)
- Upgrade Postgres from version 13 to version 17 [#616](https://github.com/azavea/echo-locator/pull/616)
- Upgrade Django from version 3.2 to 5.2 [#616](https://github.com/azavea/echo-locator/pull/616) [#622](https://github.com/azavea/echo-locator/pull/622)
- Update SSL cert resource creation with validation [#623](https://github.com/azavea/echo-locator/pull/623)
- Parameterize and update URLs to analysis files [#627](https://github.com/azavea/echo-locator/pull/627)
- Edit neighborhood data & images for new UI [#695](https://github.com/azavea/echo-locator/pull/695)
- Refactor networks data state to support place comparisons [#699](https://github.com/azavea/echo-locator/pull/699)
- Refactor user authentication APIs [#718](https://github.com/azavea/echo-locator/pull/718)
- Implement units design changes [#776](https://github.com/azavea/echo-locator/pull/776)
- Allow un-routable neighborhoods to be recommended [#806](https://github.com/azavea/echo-locator/pull/806)
- Update neighborhood data [#821](https://github.com/azavea/echo-locator/pull/821)

### Fixed

- Fix staging deploy workflow [#613](https://github.com/azavea/echo-locator/pull/613)
- Fix staging basemap glyphs error [#707](https://github.com/azavea/echo-locator/pull/707)
- Refactor text search desktop list view [#764](https://github.com/azavea/echo-locator/pull/764)
- Fix neighborhood detail and wizard UX bugs [#762](https://github.com/azavea/echo-locator/pull/762)
- Fix various modal & autocomplete UX issues [#766](https://github.com/azavea/echo-locator/pull/766)
- Fix incorrect topTen tag in preview cards [#795](https://github.com/azavea/echo-locator/pull/795)
- Offset modals if mobile keyboard open [#774](https://github.com/azavea/echo-locator/pull/774)
- Clean up following data update [#777](https://github.com/azavea/echo-locator/pull/777)
- Update boston school choice link [#778](https://github.com/azavea/echo-locator/pull/778)
- Prevent users from unselecting all regions in filters [#794](https://github.com/azavea/echo-locator/pull/794)

[unreleased]: https://github.com/azavea/echo-locator/compare/3.0.0...HEAD
[3.0.0]: https://github.com/azavea/echo-locator/compare/667a89b...3.0.0
