# Personal Music Listening History

A reproducible data-analysis project exploring my personal music
listening history across streaming services.

The project started from a Spotify listening-history export and is being
designed to incorporate additional streaming-history sources over time.
The goal is to create a common analytical dataset so that listening
behavior can be explored consistently, regardless of the original
provider or file format.

## Project goals

-   Build a clean, reproducible listening-history dataset.
-   Preserve the original source information and its provenance.
-   Normalize different source formats into a common event-level model.
-   Explore listening volume, habits, artists, tracks, albums, and
    changes over time.
-   Understand how listening behavior evolves when music consumption
    shifts between providers.
-   Keep the data model extensible for future sources.

## Data sources

The project currently works with three different export formats:

-   **JSON** listening-history data
-   **HTML** watch/listening-history data
-   **CSV** streaming-history data

The important design principle is that these formats are **not merged
directly**. Each source is parsed independently and mapped into a common
schema before the records are combined.

``` text
JSON ──┐
       │
HTML ──┼──> source-specific parsing
       │             │
CSV ───┘             ▼
              common event schema
                     │
                     ▼
                SQLite database
                     │
              ┌──────┴──────┐
              ▼             ▼
             SQL          Python
```

## Current dataset

The current Spotify history contains:

-   **62,581 listening events**
-   **18,073 unique tracks**
-   **9,164 unique artists**
-   **14,689 unique albums**
-   **166,247.5 minutes** of recorded playback
-   **2,770.8 hours** of recorded playback
-   approximately **115.4 days** of recorded playback
-   coverage from **2020-12-04** to **2026-09-08**

Additional streaming-history data has also been inspected and prepared
for future integration. The final multi-provider dataset will be
validated before being used for cross-provider analysis.

## Data model

The current normalized event table is:

`unified_listening_history`

The schema is designed around an event-level representation. Important
fields include:

  Field                  Purpose
  ---------------------- ----------------------------------------------
  `event_id`             Unique listening event identifier
  `provider`             Source/provider of the event
  `played_at`            Event timestamp
  `played_date`          Calendar date
  `year`                 Year of the event
  `month`                Month of the event
  `weekday`              Day of the week
  `hour`                 Hour of the event
  `content_type`         Type of content
  `track_name`           Track/title
  `artist_name`          Artist
  `album_name`           Album/title set where available
  `provider_track_id`    Provider-specific track identifier
  `provider_artist_id`   Provider-specific artist identifier
  `provider_album_id`    Provider-specific album/title-set identifier
  `ms_played`            Recorded playback duration in milliseconds
  `minutes_played`       Playback duration in minutes
  `platform`             Device/platform
  `country`              Country/territory where available
  `reason_start`         Playback start reason where available
  `reason_end`           Playback end reason where available
  `shuffle`              Shuffle state where available
  `skipped`              Skip state where available
  `offline`              Offline state where available
  `offline_timestamp`    Offline timestamp where available
  `incognito_mode`       Incognito/private-mode state where available
  `source_file`          Original source file
  `source_format`        Original source format

Not every provider supplies every field. Missing information is
represented as missing data rather than being inferred or fabricated.

## Why normalize?

The three sources use different terminology and structures.

For example, a track title may be called `master_metadata_track_name`,
`Product Name`, or represented by the title of a YouTube Music watch
entry.

Instead of making the analysis depend on those source-specific names,
the ingestion process maps them to a common concept:

``` text
source field(s)
      ↓
canonical field
      ↓
unified event
```

This makes the downstream analysis provider-independent while preserving
the ability to trace an event back to its original source.

## Exploratory work completed

Initial exploration has focused on understanding the structure and
quality of the source data before merging it.

Examples include:

-   discovering the SQLite database schema;
-   counting events and unique tracks, artists, and albums;
-   measuring total recorded playback;
-   examining listening activity by year;
-   checking identifier consistency in streaming-history data;
-   investigating missing metadata;
-   examining device-specific patterns;
-   identifying playback-duration anomalies;
-   inspecting timestamp formats and timezone considerations.

One useful finding from the streaming-history inspection was that track
identifiers can be highly consistent even when higher-level
artist/title-set metadata is missing. This supports treating track
identity and artist/album metadata as separate, optional components of
an event rather than requiring a complete metadata hierarchy for every
record.

## Analytical direction

The next stage is to build a validated unified dataset and then
investigate questions such as:

-   How does overall listening activity change over time?
-   How does listening volume vary by year and month?
-   Which artists and tracks dominate different periods?
-   Which artists remain persistent over time?
-   Which artists appear, disappear, or return?
-   How does listening behavior differ by platform/device?
-   How does playback and skipping behavior change over time?
-   How does the composition of listening change as music consumption
    moves between providers?

A particular exploratory observation so far is that listening activity
varies substantially from year to year, with a notable peak in 2023,
while the surrounding years also show substantial activity. The next
analyses will test this pattern at finer time scales and across the
complete multi-provider history.

## Reproducibility principles

The project follows a few simple rules:

1.  **Keep raw data separate from derived data.**
2.  **Do not overwrite source values during normalization.**
3.  **Represent unavailable information as missing rather than inventing
    it.**
4.  **Keep provider-specific identifiers alongside canonical fields.**
5.  **Record source provenance for normalized events.**
6.  **Validate record counts and key fields after transformations.**
7.  **Keep transformations reproducible in code rather than relying on
    manual edits.**

## Tools

The analysis environment currently uses:

-   Python
-   pandas
-   SQLite
-   Jupyter notebooks
-   VS Code

The database is queried primarily with SQL, while Python/pandas is used
for exploratory analysis, transformation, visualization, and later
statistical work.

## Project structure

The project is evolving, but the intended structure is approximately:

``` text
spotify_project/
├── spotify.db
├── spotify_spotify_only_backup.db
├── README.md
├── raw/
├── analysis/
│   └── notebooks/
└── ...
```

As the project evolves, raw source files, transformation code,
notebooks, and derived outputs should remain clearly separated.

## Next milestone

The immediate next step is to design and implement the **v2 canonical
schema** for the combined listening history.

The intended pipeline is:

``` text
Extract
   ↓
Parse each source
   ↓
Normalize fields
   ↓
Validate
   ↓
Load into unified SQLite database
   ↓
Analyze with SQL + Python
```

The database should then become the stable analytical foundation for the
project, while future streaming-history sources can be added through the
same normalization process.

## Notes

This repository contains personal listening-history data. If publishing
the project publicly, review the exported files carefully and consider
whether raw listening history, timestamps, identifiers, URLs, device
information, or other metadata should be excluded from the public
repository.

------------------------------------------------------------------------

*Project status: exploratory analysis and data-model design.*
