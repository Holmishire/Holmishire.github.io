<style>
	code { background-color: lavender; color: maroon; }
	table { margin-left: auto; margin-right: auto; background-color: ghostwhite; }
	th { padding-left: 20px; }
	td { padding-left: 20px; }
</style>

# CUSTOM TAGS

Mechanic tags.

| field     | description                                                  | examples                                      |
|:----------|:-------------------------------------------------------------|:-------------------------------------------|
| `tag`       | Curated basic tags. Includes [the Big Three](#big3).       | `Highlight`; `reprint-canon`; `color-bend`    |
| `with`      | Optional card elements.                                    | `flavortext`; `remindertext`; `watermark`     |
| `watermark` | Watermarks.                                                | `embereth`; `desparked`; `orzhov`             |
| `frame`     | Card frames, grouped by pioneering mechanic.               | `adventure`; `dfc`; `saga`; `promo`           |
| `token`     | Types, keywords, & other attributes of created tokens.     | `Zombie`; `artifact`; `flying`; `can't-block` |
| `counter`   | Names & categories of created counters.                    | `PP`; `MM`; `keyword`; `lifelink`; `spore`    |
| `otag`      | Assorted card functions; sorta like scryfall tagger.       | `alt-cost`; `mv1-matters`; `symmetrical`      |

Flavor tags.

| field     | description                                 | examples                                 |
|:----------|:---------------------------------------------------------------|:---------------------------------------|
| `plane`     | Plane, or universes beyond setting.         | `theros`; `primja`; `forgotten-realms` |
| `character` | Characters in art, cardname, or flavortext. | `greensleeves`; `aenin`; `kaede`       |
| `atag`      | Assorted art themes and entities.           | `female`; `color-saturated`; `wintry`  |

Filing tags.

| field    |  description                             | examples                                      |
|:---------|:-----------------------------------------------------------------|:----------------------------------------------|
| `cycle`    | Multi-card cycles, even if incomplete.   | `horizontal-chants`; `vertical-UND-minotaurs` |
| `mechanic` | Designer of featured custom mechanics.   | `holmishire`; `herziquerzi`                   |
| `giftee`   | The user for which a card was designed.  | `flaredirector`; `cool_beens`                 |

---

## The Big Three {#big3}

As this site compiles cards both from regular sets and from community events, a good chunk of the designs were subject to outside constraints—not least of which being time. As a proponent of archival records, it would feel revisionist of me to erase my past mistakes. At the same time, I don't want readers to assume that I still stand by each and every card on my site, so these three tags are implemented:

| tag       | description                                        |
|:----------|:---------------------------------------------------|
| `Highlight` | Cards that I am especially proud of.               |
| `Underdark` | Cards that I am especially _not_ proud of.         |
| `Workshop`  | Cards that I want to re-tweak for future projects. |

It is notable that while most `Workshop`-tagged cards fall under `Underdark`, this is not always the case. **Chortle of Selkies** and **Earnest Vassal** are both `Highlight`-tagged. The former is but <mana-u><mana-u> away from, in my view, perfection. The latter is a solid design with poignant flavortext, but marred by the "basic mana" mechanic. As a counter-example, **Treachery Unveiled** is an `Underdark`-tagged card: as written, it behaves merely as a fog, but little need change to fix this oversight.

![Chortle of Selkies](https://holmishire.github.io/sets/SV-files/img/26.png) ![Earnest Vassal](https://holmishire.github.io/sets/SS-files/img/11.jpg) ![Treachery Unveiled](https://holmishire.github.io/sets/CC-files/img/4.png)

## otag

| tag                      |     | type     | description                                                                         |
|:--------------------------|:---:|:----------|:-------------------------------------------------------------------------------------|
| `alt-cost`               |     | function | `alternative cost`, `additional cost`,<br>`mana-spent-matters`, `renew`, MDFCs, etc |
| `banish`                 | [ ] | role     | `banish`, `haven` & `purgatory`                                                     |
| `body`                   |     | role     | Results in a creature that can engage in combat.                                    |
| `body-conditional`       |     | role     | Results in a creature, sometimes.                                                   |
| `evasion`                | [ ] | role     | `evasion` & `gives evasion`                                                         |
| `fog`                    | [ ] | role     | `fog`, `pseudo-fog`, & `mass-shrink`                                                |
| `hate`-[effect]          | [x] | function |                                                                                     |
| `holmwalker`             |     | shape    | Creatures that become planeswalkers w/o flipping.                                   |
| `indefinite-effect`      | [x] | function |                                                                                     |
| `mv1-matters`            |     | theme    |                                                                                     |
| `noncanon-creature-type` |     | function |                                                                                     |
| `removal`                | [x] | role     |                                                                                     |
| `symmetrical`            | [x] | function | Effects that affect all players equally.                                            |
| `typal-coupling`         | [x] | function | Effects that care about multiple subtypes.                                          |

## atag

