# dataset-european-royalty

Data for the [Relationship Visualizer](https://github.com/izanmaacv/relationship-visualizer). It covers 32 people connected to eight kingdoms and duchies and their royal houses from 1485 to 1558, in yearly steps.

## View and use

- **View now:** [Open this dataset](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-european-royalty)
- **Use in a self-hosted viewer:** Add `?data=izanmaacv/dataset-european-royalty` to the viewer URL. To always show it in the work selector, add this URL to the app's `src/datasets.ts`:

```text
https://raw.githubusercontent.com/izanmaacv/dataset-european-royalty/HEAD/dist/dataset.json
```

This repository can also be used as a template for your own dataset.

## Version

| Item | Value |
|---|---|
| Data format | `1.0` |
| Compatible tool | `1.0.0` or later |
| Check | `node tools/dataset.mjs version` |
| Pin a version | `?data=izanmaacv/dataset-european-royalty@<tag>` |

## License

The data is released under [CC0 1.0](LICENSE). You may use, modify, and redistribute it freely, including commercially, without permission or attribution.

`tools/` is excluded. It contains app code under the same [MIT License](tools/THIRD_PARTY_LICENSES.txt) as the app. The included Zod code is also under the MIT License.

## Files

| Path | Contents |
|---|---|
| `meta.json` | Work title, timeline, relation types, and layout settings |
| `characters/` | One file per person |
| `groups/` | Nations and royal houses, one file per group |
| `dist/dataset.json` | Generated file loaded by the app; do not edit by hand |
| `tools/dataset.mjs` | Validation and integration tool generated from the app's `scripts/dataset.ts` |

See the app's [DATA_SCHEMA.md](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md) for authoring details.

## Validate and build

Use Node.js 24. No additional installation is needed.

```sh
node tools/dataset.mjs validate .   # validate only
node tools/dataset.mjs build .      # validate and generate dist/dataset.json
```

After changing the data, run `build` and commit `dist/dataset.json` as well. CI will fail if the generated file is stale.

## Dataset rules

- **Display time:** The app shows the state on December 31 of each year. Facts that begin and end within the same year are not shown. Exceptions: Anne of Cleves's marriage (January–July 1540) and Catherine Howard's service to her are shown in 1540 by setting their end to `1540`.
- **Appearance:** People born before 1485 appear from the beginning; others appear from their birth year.
- **Marriage:** Only marriages declared invalid are ended. Widowed couples remain connected so their family-tree relationship is clear.
- **Nation:** Membership reflects the realm ruled at the time or the court where a person lived. Dead people belong to no nation. If a person belongs to two nations, mark the main one with `primary`.
- **House:** A person's birth house; marriage does not change it.
- **Wars and alliances between nations:** Major wars and alliances among England, France, Spain, the Habsburg Empire, Scotland, Brittany, Portugal, and Cleves are included. This is not a complete list of wars or diplomatic relations.
- **Stepchildren:** Only Catherine Parr is marked as a stepmother, reflecting her close relationship with the children.

## Sources

Birth and death dates, parentage, and marriages were checked against [Wikidata](https://www.wikidata.org/) (CC0); nations, houses, wars, and treaties were checked against English Wikipedia. Links to people, nations, houses, and supporting historical pages are in each group's `external_links`. These sources were not checked against scholarly books or primary sources.

Where sources disagree on a date:

| Item | Source disagreement | Dataset choice |
|---|---|---|
| Anne Boleyn's birth year | c. 1501 or c. 1507 | c. 1501 |
| Anne of Cleves's birthday | 28 June or 22 September 1515 | 1515 |
| Annulment of Anne of Cleves's marriage | 9 or 12 July 1540 | 9 July |
| Death of Claude of France | 20 or 26 July 1524 | July 1524 |
| Death of Eleanor of Austria | 18 or 25 February 1558 | February 1558 |
| Birth of Philip the Handsome | 22 June or 22 July 1478 | 1478 |

The Rough Wooing is recorded from December 1543, the start date given by English Wikipedia, rather than the proposed 24 August 1542 date.
