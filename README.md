# Avengers: Doomsday watchlist

Before *Avengers: Doomsday*, Joe Russo told The Times that all you really need to watch first is "Endgame and Loki." I wanted to see if that holds up, so I mapped 48 Doomsday characters across 95 Marvel titles and checked what each watchlist actually prepares you for.

![Hours each watchlist takes, with the share of characters and plot scenes it covers](figures/list_hours.png)

Want to see who connects to whom? There's an [interactive version of the character network](https://public.flourish.studio/visualisation/31227638/) on Flourish.

## What I found

- Russo's picks take 13.3 hours and introduce 7 of the 36 confirmed characters (19%). If "Endgame" means the 2026 Encore cut, they also catch 4 of the 7 setup scenes.
- Disney's official countdown list takes 41.7 hours. It covers 83% of the confirmed cast but only 2 of the 7 setup scenes.
- 8 titles and 17.5 hours are enough for 81% of the cast and 6 of the 7 scenes. Covering everything that can be covered takes 41.2 hours, about as long as Disney's list.

## Which Endgame?

The quote doesn't say which cut Russo meant. The 2019 film has no Doomsday setup scenes. The Encore re-release from September 2026 adds four of them. I count both and show them as two separate rows. The headline numbers use Encore, since that's the reading kindest to Russo.

## How it works

Characters and titles are nodes in a graph. An edge means a character appears in a title, and it stores how big the role is:

| Level | Meaning |
|---|---|
| 2 | Central role, or the character has their own arc |
| 1 | Supporting role with dialogue |
| 0 | Cameo or credits scene only |

You "know" a character once you've seen them at level 1 or higher, in the same version. Recasts and alternate-universe variants don't count.

Plot is measured with setup scenes: the handful of scenes that point straight at Doomsday, most of them credits scenes. There are 8. One of them is only in the December 2026 re-release of *Spider-Man: Brand New Day*, which isn't out everywhere yet, so the watchlists aim for the other 7. Four more scenes that fans later read as Doomsday setups are kept in the data but not counted.

The watchlists come from a small set-cover model in PuLP. It picks the titles with the lowest total runtime that still reach a target, like 80% of the cast and 80% of the scenes. Series count as whole seasons.

Two confirmed characters can't be reached by any title. Doctor Doom only shows up in credits scenes so far, and Steve and Peggy's son hasn't appeared yet. That makes 34 of 36 (94%) the ceiling.

## Run it yourself

The easiest way is Colab. Open a notebook in `notebooks/`, click **Open in Colab** at the top, and upload the four CSVs from `data/processed` when it asks.

To run it locally:

```
git clone https://github.com/Zeldano118/avengers-doomsday-watchlist.git
cd avengers-doomsday-watchlist
pip install -r requirements.txt jupyter
jupyter notebook notebooks/
```

Each notebook rebuilds the graph from the CSVs, so they run on their own. PuLP is pinned to 3.3.2 because the 4.x releases don't come with a solver.

## What's in this repo

```
data/processed/   the four tables everything is built from
data/output/      watchlist.json for the web tool, plus the Flourish network files
figures/          the three charts
notebooks/        01_explore, 02_coverage, 03_watchlist
```

`01_explore` checks the data, builds the graph and draws the character map. `02_coverage` scores Russo's list and Disney's list. `03_watchlist` finds the shortest lists, works out my own, and exports the files in `data/output`.

The tables:

| File | Rows | Columns |
|---|---|---|
| `characters.csv` | 48 | character_id, name, actor, group, status (confirmed, teased, rumor), status_source, notes |
| `titles.csv` | 95 | title_id, title, type (film, series_season, short, special), year, studio, runtime_min, in_russo_list, in_disney_list, notes |
| `appearances.csv` | 249 | character_id, title_id, role_level (0 to 2), version (same, recast, variant), basis (credits, reported, scene), notes |
| `setups.csv` | 12 | setup_id, title_id, description, characters (separated by `;`), placement, link_type (direct, interpreted), source, notes |

The files are UTF-8 with a BOM, so read them with `encoding="utf-8-sig"`.

## Sources and limits

- Cast status comes from Disney's own cast announcement where possible, then from trade press. Every character has a source link.
- Appearances follow each title's credits. A few come from reporting or from the scene itself, and the `basis` column says which.
- The data is current as of December 12, 2026, six days before release. The final film may use some characters differently.
- Role levels are my own calls. Someone else might rate a few of them differently.
- The runtime for the *Brand New Day* re-release is an estimate based on reports.

## License

The code in `notebooks/` is under the MIT License (see `LICENSE`). The data in `data/` and the charts in `figures/` are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), so you can reuse them as long as you credit me.

This is an unofficial fan project. It isn't affiliated with or endorsed by Marvel Studios or Disney, and character names and titles belong to their owners.

## Author

Zeldano Shan Oeffie (Zel)

[zeldanooeffie.com](https://zeldanooeffie.com) · [Medium](https://medium.com/@kerjaanzeldano) · [LinkedIn](https://www.linkedin.com/in/zeldanoshanoeffie) · [GitHub](https://github.com/Zeldano118)

If you use the data, the **Cite this repository** button in the sidebar gives you a ready-made citation.
