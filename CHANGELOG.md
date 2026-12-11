<!--
CHANGELOG.md
Copyright (C) 2026 Stefano Natangelo
SPDX-License-Identifier: AGPL-3.0-only
-->

# Changelog

## 1.0.1.0 — 2026-12-11

- Add Reviewer and other lists inside workflow side panels: the page numbers were hidden behind a "☰ Menu" bar meant for the stage menu, so reviewers after the first page could not be reached. They now stay in view, as one bar across the width with Previous at the start, Next at the end and keys at least 44 px.
- Page numbers of all lists on phones use the same finger-sized bar.
- Side panels (Add Reviewer form and others): the last buttons could end up under the tab and address bar of phone browsers that lay it over the page. Panels now take only the visible height and leave room below the last buttons.
- Review Discussions in the workflow: the older OJS grid now looks like the Files and Reviewers boxes beside it (border instead of shadow, same title, same button, aligned text).

## 1.0.0.1 — Maintenance release

- Align the public release tag and archive name with the four-part PKP plugin version.
- Document privacy, local processing and private security reporting.
- Add allowlisted deterministic packaging, archive verification and MD5/SHA-256 generation in CI.
- No changes to runtime PHP, CSS, JavaScript or translations.

## 1.0.0 — 2026-11-23

First release.

- Phone layout for the OJS 3.5 back end: slide-in ☰ menu, collapsible workflow stage bar, pages and dialogs that fit the screen.
- Tables, submission lists, plugin lists and Users & Roles shown as labelled cards, with the user name in bold on top and each start date next to its role.
- Tabs (journal, website, workflow and distribution settings, profile, site administration): one row that scrolls sideways and stays below the header, with the active tab joined to its panel. A sideways swipe, also slightly slanted and also on the grey page below a short panel, opens the next or previous tab, inner tabs first; on a text field too, unless it is the one being typed in. The coloured line stays only on the open tab, and the focus dot appears only with the keyboard.
- Fewer boxes inside boxes: Tasks panel, Counter R5 Reports, Announcements, Institutions, statistics and lists inside settings tabs fill their space, without repeated titles; the Export button sits on the title line.
- Editorial Activity: a ring sized to the screen, with the stages listed beside it; Trends rows show the name on top and the figures side by side.
- Statistics charts: fewer dates under the chart, without the year when they share it, so the labels do not overlap.
- Side panels with a form, new or older (Hosted Journals > Edit, Metadata, Filters, Create Section, Navigation > Edit…): labels and fields keep a margin from the edge of the screen. Fields that took part of the width (Profile and other older forms) use the whole width, one per line.
- Grids inside side tabs (Workflow Settings > Components and the like): buttons stay inside the header and rows use the full width.
- Multilingual forms with a second language shown: the two languages one below the other instead of two half-width columns.
- The journal switcher and the other header buttons close the ☰ menu when they open their own.
- Navigation menu editor: Assigned and Unassigned one below the other, each opening and closing with a tap on its title; widening the window past 900 px without reloading gives back the headings as OJS makes them.
- DOIs: filters above the list, no title repeating the tab name. Invite to a role: the step bar fits the screen.
- No changes above 900 px; site-wide plugin with no settings.
- English and Italian localizations.
