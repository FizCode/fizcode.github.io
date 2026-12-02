---
title: AniManga Info
order: 1
summary: Seasonal anime, rankings, search, detailed anime & manga pages and bookmarks, powered by AniList and MyAnimeList. A modular Jetpack Compose app with Material 3 dynamic color, which I designed and built end to end.
description: My own Android app for seasonal anime, rankings, search and bookmarks, built with Jetpack Compose and Material 3.
platform: Android
role: Design & development
year: 2024 – Present
team: Solo

# homepage card
featured: true
badge: Featured · My own app
links:
  - { label: Get it on Google Play, href: 'https://play.google.com/store/apps/details?id=dev.fizcode.animanga', icon: download }
  - { label: animanga.fizcode.dev, href: 'https://animanga.fizcode.dev', icon: external }
tags: [Compose, Koin, Ktor, Navigation 3]
icon: grid

stack: [Kotlin, Jetpack Compose, Material 3, Navigation 3, Koin, Ktor, Room, DataStore, Coil, Fastlane, AniList, MyAnimeList]
statChip: Live on Google Play
screens:
  - { src: ./animanga/dashboard.png, alt: AniManga Info home screen with Current Season, Top Airing and Top Ranking anime }
  - { src: ./animanga/seasonal.png, alt: Seasonal list for Fall 2026 with ratings, studios and genres }
  - { src: ./animanga/detail.png, alt: Anime detail page for Fullmetal Alchemist Brotherhood with rank, popularity and a bookmark button }

features:
  - icon: grid
    title: Seasonal anime
    text: See what is airing this season at a glance.
  - icon: gauge
    title: Rankings
    text: Browse the top anime and manga.
  - icon: search
    title: Search
    text: Find any anime or manga by name.
  - icon: bookmark
    title: Bookmarks
    text: Keep a personal list of what to watch and read next.

highlights:
  - title: 17 Gradle modules
    text: Ten feature modules and seven core modules, with dependencies that only point downwards.
  - title: Two APIs, one details page
    text: MyAnimeList and AniList are fetched in parallel; AniList is optional, so a failure never blanks the page.
  - title: One way to load a section
    text: A shared MVI base reloads any section on pull-to-refresh or a settings change, and drops stale requests.
  - title: 57 unit test files
    text: Mappers, use cases, ViewModels, local storage, response parsing, and a check that the whole Koin graph builds.
  - title: Convention plugins
    text: Ten Gradle convention plugins keep every module's build setup in one place.
  - title: Fastlane to Google Play
    text: Lanes for tests, a signed bundle, upload to internal testing and promotion to production.

next: cashier
---

## Overview

AniManga Info is my own app for following **seasonal anime and manga**, designed and built end to end.

It is live on [Google Play](https://play.google.com/store/apps/details?id=dev.fizcode.animanga), and it has its own website, [animanga.fizcode.dev](https://animanga.fizcode.dev), with a tour of the app and its [privacy policy](https://animanga.fizcode.dev/privacy/).

There is no account, no ads and no tracking: bookmarks and settings stay on the phone, and the anime and manga data comes straight from MyAnimeList and AniList.

## Why I built it

A study project that **grew into a real app**.

I started AniManga Info in August 2024 as a place to practise building an Android app the way a team would: in modules, with layers, tests and a release pipeline, not as a single screen in a sample. Anime and manga gave it real data from public APIs, and enough screens to make the architecture matter.

<!-- YOUR WORDS: what made you start it? For example, what you missed in other anime apps, or what you wanted to learn (modularisation, MVI, Navigation 3 …). One or two sentences. -->

Today it is published on Google Play, and I keep working on it.

## Design

The **settings are part of the design**, not an afterthought: they change how the whole app looks and what it shows.

- **Material You.** On Android 12 and up the colors come from the wallpaper, in light, dark or system theme.
- **Four title styles.** Anime have a default, synonym, Japanese and English title. Readers know a show by different names, so they choose which one the whole app shows.
- **A content filter.** Lists can show only safe titles, include suggestive ones, or everything. It is off by default and applies everywhere at once.
- **A design system module.** Cards, chips, tabs, shimmer placeholders, empty and error states with their own illustrations and animations live in `core/designsystem`, so every feature looks and behaves the same.

<!-- YOUR WORDS: a design decision you are proud of, or one you changed after using the app. Where did you design it (Figma?), and what did you change on the way? -->

## Architecture

The app is split into **17 Gradle modules**, and dependencies only point one way: `app` → features → core.

```text
app            entry point, navigation host, dependency graph
feature/       anime · seasonal · manga · bookmark · ranking · search
               mediadetails · settings · onboarding · dashboard
core/          common · designsystem · navigation · network
               mal · database · datastore
```

Most features have an `api` module, with only the routes other features navigate to, and an `impl` module with the code. Inside `impl` there are three layers:

- **presentation**: Compose screens and ViewModels that expose one immutable state;
- **domain**: use cases, repository interfaces and models, with no Android or network types;
- **data**: repositories that turn API responses and database records into domain models.

A feature never sees a response class or a Room entity outside its data layer, so changing an API touches one place.

## Challenges

### Two APIs, one details page

MyAnimeList has the scores, rankings and information; AniList has the cast, staff and characters. A details page asks **both at the same time** and merges the answers. AniList is treated as optional: if it fails, the page still shows everything MyAnimeList returned instead of an error.

### Reloading without stale results

The home screen has three sections that load on their own. Each one reloads on pull-to-refresh and whenever the content filter changes in Settings. A shared `loadSection` in the MVI base ViewModel handles both, and cancels the request in flight when a new one starts, so an old answer never overwrites a newer one.

### Long lists of cast and staff

Popular shows have hundreds of cast and staff entries. They load **page by page** as you scroll. A reusable paged ViewModel keeps the first page's loading, empty and error states separate from the pages after it, so a failed page shows a retry at the bottom instead of replacing the list.

### Links that open in the app

Any title can be shared as a link like `animanga.fizcode.dev/details/tv/5114`. With a verified Digital Asset Links file on that domain, Android opens it straight in the app. The app waits until it knows whether to show the introduction, then opens the shared title on top.

<!-- YOUR WORDS: the bug or problem that took you longest, and what you learned from it. -->

## Testing and delivery

- **57 unit test files** cover mappers, use cases, ViewModels, the local data source and response parsing, plus a test that the whole Koin dependency graph can be built.
- **Convention plugins** in `build-logic` hold the shared Android, Compose, Koin, Room and test setup, so a new module is a few lines.
- **Four build variants** (`dev` and `prod`, debug and release) install side by side, and debug builds are labelled in the launcher.
- **Fastlane** runs the tests, builds the signed Play bundle, uploads it to internal testing and promotes it to production. **GitHub Actions** builds the release on every pull request to a release branch.

## Shipping it

Publishing was its own project: the store listing and screenshots, the content rating, a [privacy policy](https://animanga.fizcode.dev/privacy/) that matches what the app does, the Data safety form, and the website that verifies the app's links.

## What's next

<!-- YOUR WORDS (optional): what you learned from the whole project. Keep plans general, so this section stays true without updates. -->

AniManga Info is a **living project**.

I keep improving it in small releases, and the app on Google Play is always the latest version. If a change affects what the app does with your data, the [privacy policy](https://animanga.fizcode.dev/privacy/) is updated before that release ships.
