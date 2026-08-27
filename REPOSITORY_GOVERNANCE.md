# Repository Governance Contract

Policy ID: `ng-repo-governance/1.0.0`
Last reviewed: 2026-08-27

## Identity

- Repository: `Yesol-Pilot/awesome-geo`
- Lifecycle class: `personal-reference-collection`
- Current and intended owner: `Yesol-Pilot`
- Canonical branch: `main`
- Visibility: `public`
- Transfer state: `NOT_REQUIRED`
- Production status: `REFERENCE_ONLY`

## Purpose and boundaries

This repository is a personal geospatial reference index. It is not an approved location-data source, navigation service, map license, safety authority, or production dependency set.

- Datasets, maps, APIs, libraries, and tools retain source, date, license, geographic coverage, resolution, update cadence, and maintenance state where practical.
- Location data may expose homes, workplaces, movements, vulnerable populations, infrastructure, or regulated areas and requires privacy and use review.
- Coordinates, boundaries, routes, opening hours, and imagery may be stale, incomplete, disputed, or differently licensed across regions.
- Executable GIS tools, notebooks, containers, plugins, and downloads require dependency, malware, and data-rights review before use.

## Required controls

- [ ] Run full-history secret, license, dead-link, dataset-rights, privacy, dependency, and provenance audits.
- [ ] Mark stale, abandoned, disputed, unsafe, or license-unclear resources.
- [ ] Separate descriptive references from executable tools and downloadable datasets.
- [ ] Require location privacy, accuracy, attribution, regional license, and safety review before company adoption.

## Exit criteria

The repository is `REFERENCE_COMPLIANT` only when source, date, coverage, and license lineage are visible, sensitive-location risks are disclosed, stale material is marked, and ownership remains intentionally personal.

The presence of this file alone is not geospatial accuracy or safety approval.
