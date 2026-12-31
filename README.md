# GIS Data Radar

**A catalog of public GIS data and research resources, with the source and limits of each one.**

GIS means geographic information: data that can go on a map. If you want to know whether a kind of data exists, whether you can use it and what the catch is, start here. It lists datasets, data platforms, analysis methods, showcase sites and tools, mainly about Taiwan, Japan and the whole world. The entries and reports are in Chinese.

**English** · [繁體中文](README.zh-TW.md) · [Browse the index](resources/index.md) · [Report a problem](https://github.com/ianlkl11234s/gis-data-radar/issues)

<!-- Automation: the daily report list lives in README.zh-TW.md under "## 最新日報". Add new entries there, not here. -->

## What's inside

As of 2026-10-29 there are 86 entries and 30 daily reports.

| Type | Entries |
|---|---|
| Datasets | 33 |
| Data platforms | 24 |
| Analysis methods | 19 |
| Models and tools | 6 |
| Showcase sites | 4 |

- [Latest daily reports](README.zh-TW.md#最新日報): what was added and why it matters.
- [Index](resources/index.md): browse by type, region and topic.
- [`resources/catalog.json`](resources/catalog.json): the full catalog for programs, described by [a JSON schema](schemas/resource.schema.json).
- [Maintenance notes](docs/maintaining.md): how entries are written and updated.

## How it works

- **Every entry needs proof:** the [schema](schemas/resource.schema.json) requires at least one evidence link, with a note on what that link supports.
- **Unknown stays unknown:** first publication, source update, discovery and last check are four separate dates. If the source gives no publication date, it stays `null`. In the [catalog](resources/catalog.json), 63 of 86 entries have none.
- **"Integrated" must say where someone looked:** each status comes with the scope that was checked, such as which files and which version, so it is not read as "tested and running".
- **Each type has its own required fields:** datasets and platforms need access and license fields. Methods and tools need use cases, limits and source links.

## Before you use it

- **This is a list for evaluation, not a data store.** It holds no third-party data and grants no license for it. Read each source's terms.
- **Public to view does not mean free to share.** Unclear licenses are marked as unconfirmed.
- **Information has a date.** Each entry records when it was last checked. Sources may change after that.
- **Most entries are only candidates.** 80 are marked `candidate`. The other 6 are marked `integrated`, which means part of them appears in source code, not that it was tested running.

## License

This repository doesn't have a license yet. You can read the contents, but please [ask first](https://github.com/ianlkl11234s/gis-data-radar/issues) if you want to reuse them.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
