[日本語](README.md) | English

# dataset-star-wars

An unofficial relationship dataset for the nine Star Wars saga films, made for [relationship-visualizer](https://github.com/izanmaacv/relationship-visualizer). Follow characters, families, apprenticeships, and factions in theatrical release order: IV → V → VI → I → II → III → VII → VIII → IX. Spin-offs, television series, and books are outside the scope.

## View and use

1. Save this repository's `dist/dataset.json` to your device.
2. Open [relationship-visualizer](https://relationship-visualizer.izanma-acv.workers.dev/).
3. Click the work title in the upper left, choose “Open local dataset.json” (「手元の dataset.json を開く」), and select the file. It stays in your browser.

For a first viewing, leave spoiler protection on and advance only as far as the last film you watched. The raw JSON, source pages, and external links can contain spoilers.

## Version

| Item | Value |
|---|---|
| Data format | `1.4` |
| Compatible tool | `1.8.0` or later |
| Check | `node tools/dataset.mjs version` |

## License

[CC0 1.0](LICENSE) applies to the original compilation and descriptions. The `tools/` directory and bundled Zod are excluded and remain under the [MIT License](tools/THIRD_PARTY_LICENSES.txt).

This is an unofficial fan project. The Star Wars titles, characters, and other underlying rights belong to Lucasfilm, Disney, and their respective rights holders. This project is not affiliated with, endorsed by, or sponsored by them. CC0 does not cover rights in the original works or characters.

## Files

| Path | Contents |
|---|---|
| `meta.json` | Title, release-order timeline, relation types, and layout |
| `characters/` | One file per character |
| `groups/` | One file per faction or family |
| `dist/dataset.json` | Generated file read by the app; do not edit by hand |
| `tools/dataset.mjs` | Bundled validator and builder; do not edit by hand |

See the app's [data format](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.en.md) for authoring details.

## Edit the dataset

Use Node.js 24. No dependencies need to be installed.

```sh
node tools/dataset.mjs validate .
node tools/dataset.mjs build .
```

After changing the source data, build and commit the updated `dist/dataset.json`. CI checks that the generated file is up to date.

## Dataset conventions

- **Release-order snapshots:** Each point shows what a viewer knows after watching up to that film. Status does not rewind to the in-universe date: someone who dies in Episode VI stays dead at the three prequel points. Prequels add newly seen people and facts about the past, such as earlier events, apprenticeships, and family relationships. A character first shown in a prequel has the status established by that film.
- **First reveals:** Appearances, aliases, kinship, affiliations, and descriptions are displayed only as the corresponding facts become known. Standard reference names identify people or groups that the films do not name aloud. For example, “Sith” labels Vader's dark-side affiliation in Episode IV without disclosing later identities.
- **Relations:** Changes are bounded by release points where needed. Earlier ties revealed in the prequels are marked as historical; facts such as kinship remain available for reference.
- **Memberships:** Each point is an end-of-film snapshot. Film-established memberships persist from their first reveal, even after a member dies, an era ends, or a group dissolves. A membership ends at the last release point of affiliation only if a film shows the character leaving, changing sides, or moving to a successor organization. Role changes do not interrupt membership, and fighting as reinforcements does not count as a transfer.
- **Diagram layout:** The default diagram uses faction boxes. Switch to the generational arrangement to organize people by parent–child and master–apprentice ties.

## Sources

Vader’s return to the Jedi is based on [Episode VI](https://www.starwars.com/films/star-wars-episode-vi-return-of-the-jedi): Luke calls his father a Jedi, and Anakin appears as a Force spirit alongside Obi-Wan and Yoda. [Dooku](https://www.starwars.com/databank/count-dooku) is revealed as the Sith apprentice Darth Tyranus in Episode II. [Rey](https://www.starwars.com/databank/rey) is counted as a Jedi from Episode IX, based on her training and confrontation at Exegol.

Reveal points follow the nine films. Cross-checks use the [official film guide](https://www.starwars.com/films), the [official Star Wars Databank](https://www.starwars.com/databank), [Disney Japan's character guide](https://starwars.disney.co.jp/character), and [Wikipedia's film synopses](https://en.wikipedia.org/wiki/Skywalker_Saga). The character files link to [Wookieepedia](https://starwars.fandom.com/wiki/Main_Page) and Japanese Wikipedia.

Appearances follow the original theatrical releases rather than additions or substitutions in later editions. The dataset leaves out details that the nine films do not establish, such as off-screen marriage details or the fates of characters whose falls are not followed by a confirmed death or survival.
