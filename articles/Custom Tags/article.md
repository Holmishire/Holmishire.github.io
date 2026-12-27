<style>
	code { background-color: lavender; color: maroon; }
	table { margin-left: auto; margin-right: auto; background-color: ghostwhite; }
	th { padding-left: 20px; }
	td { padding-left: 20px; }
</style>

# CUSTOM TAGS

Mechanic tags.

| field       | description                                                | examples                                      |
|:------------|:-----------------------------------------------------------|:----------------------------------------------|
| `tag`       | Curated basic tags. Includes [the Big Three](#big3).       | `Highlight`; `reprint-canon`; `color-bend`    |
| `with`      | Optional card elements.                                    | `flavortext`; `remindertext`; `watermark`     |
| `watermark` | Watermarks.                                                | `embereth`; `desparked`; `orzhov`             |
| `frame`     | Card frames, grouped by pioneering mechanic.               | `adventure`; `dfc`; `saga`; `promo`           |
| `token`     | Types, keywords, & other attributes of created tokens.     | `Zombie`; `artifact`; `flying`; `can't-block` |
| `counter`   | Names & categories of created counters.                    | `PP`; `MM`; `keyword`; `lifelink`; `spore`    |
| `otag`      | Assorted card functions; sorta like scryfall tagger.       | `alt-cost`; `mv1-matters`; `symmetrical`      |

Flavor tags.

| field       | description                                 | examples                               |
|:------------|:--------------------------------------------|:---------------------------------------|
| `plane`     | Plane, or universes beyond setting.         | `theros`; `primja`; `forgotten-realms` |
| `character` | Characters in art, cardname, or flavortext. | `greensleeves`; `aenin`; `kaede`       |
| `atag`      | Assorted art themes and entities.           | `female`; `color-saturated`; `wintry`  |

Filing tags.

| field      |  description                             | examples                                      |
|:-----------|:-----------------------------------------|:----------------------------------------------|
| `cycle`    | Multi-card cycles, even if incomplete.   | `horizontal-chants`; `vertical-UND-minotaurs` |
| `mechanic` | Designer of featured custom mechanics.   | `holmishire`; `herziquerzi`                   |
| `giftee`   | The user for which a card was designed.  | `flaredirector`; `cool_beens`                 |

---

## The Big Three {#big3}

As this site compiles cards both from regular sets and from community events, a good chunk of the designs were subject to outside constraints—not least of which being time. As a proponent of archival records, it would feel revisionist of me to erase my past mistakes. At the same time, I don't want readers to assume that I still stand by each and every card on my site, so these three tags are implemented:

| tag         | description                                        |
|:------------|:---------------------------------------------------|
| `Highlight` | Cards that I am especially proud of.               |
| `Underdark` | Cards that I am especially _not_ proud of.         |
| `Workshop`  | Cards that I want to re-tweak for future projects. |

It is notable that while most `Workshop`-tagged cards fall under `Underdark`, this is not always the case. **Chortle of Selkies** and **Earnest Vassal** are both `Highlight`-tagged. The former is but <mana-u><mana-u> away from, in my view, perfection. The latter is a solid design with poignant flavortext, but marred by the "basic mana" mechanic. As a counter-example, **Treachery Unveiled** is an `Underdark`-tagged card: as written, it behaves merely as a fog, but little need change to fix this oversight.

![Chortle of Selkies](https://holmishire.github.io/sets/SV-files/img/26.png) ![Earnest Vassal](https://holmishire.github.io/sets/SS-files/img/11.jpg) ![Treachery Unveiled](https://holmishire.github.io/sets/CC-files/img/4.png)

## otag

| tag                      |     | type     | description                                                                         |
|:-------------------------|----|:---------|:-------------------------------------------------------------------------------|
| `alt-cost`               |    | function | `alternative cost`, `additional cost`,<br>`mana-spent-matters`, `renew`, MDFCs |
| `hate`-[effect]          | ☑ | function | |
| `indefinite-effect`      | ☑ | function | |
| `noncanon-creature-type` |    | function | |
| `symmetrical`            | ☑ | function | Effects that affect all players equally. |
| `typal-coupling`         | ☑ | function | Effects that care about multiple subtypes. |
| `banish`                 | ☐ | role     | `banish`, `haven` & `purgatory` |
| `body`                   |    | role     | Results in a creature that can engage in combat. |
| `body-conditional`       |    | role     | Results in a creature, sometimes. |
| `evasion`                | ☐ | role     | `evasion` & `gives evasion` |
| `fog`                    | ☐ | role     | `fog`, `pseudo-fog`, & `mass-shrink` |
| `removal`                | ☑ | role     | |
| `holmwalker`             |    | shape    | Creatures that become planeswalkers w/o flipping. |
| `mv1-matters`            |    | theme    | |

## atag

| tag                            |   | type    | description                                               |
|:-------------------------------|:-:|:--------|:----------------------------------------------------------|
| `abstract-background`          | ☑ | element |                                                           |
| `color`                        |   | colour  | Art's colour matches card's color.                        |
| `color-highlight`              |   | colour  | `color`, but as a splash                                  |
| `color-saturated`              |   | colour  | `color`, but as the whole palette                         |
| `color-artifact`               |   | colour  | Art's colour matches artifact frame.                      |
| `color-gold`                   |   | colour  | Art's colour matches gold frame.                          |
| `color-`[W/U/B/R/G]`-`[colour] |   | colour  | Secondary colours associated with a color.                |
| `offcolor`                     |   | colour  | Art's colour matches faction's or mechanic's other color. |
| `offcolor-highlight`           |   | colour  | `offcolor`, but as a splash                               |
| `offcolor-highlight-rarity`    |   | colour  | Intentional splash of rarity's colour in art.             |
| `modern`, `futuristic`         |   | theme   |                                                           |
| `oriental`                     |   | theme   |                                                           |
| `underwater`                   | ☑ | theme   |                                                           |
| `wintry`                       |   | theme   |                                                           |
| `female`, `male`, `nonbinary`  | ☐ | feature | A person of the stated gender, in focus.                  |
| `furry`                        |   | feature | An anthropomorphized animal of a particular style.        |
| `mounted`                      | ☑ | feature | A mount and its rider.                                    |
| `witch`, `magical-girl`        | ☐ | feature |                                                           |
| `yaoi`                         |   | other   | Boys' love.                                               |
| `yuri`                         |   | other   | Girls' love.                                              |

### Color & Colour

The "colour" section is a bit of a pain, but it has some value to me. The general idea is that every color of Magic has its colour palette, and _generally_ the art of a card should align with that palette. As examples, lets take a look at three <mana-w> cards: **Gone Astray** for `color`; **Megni's Fervent Plea** for `color-highlight`; and **Harvest Sentinel** for `color-saturated`. All three prominently feature <mana-w>'s colour palette, but to different extents.

![Gone Astray](https://holmishire.github.io/sets/EX-files/img/11.png) ![Megni's Fervent Plea](https://holmishire.github.io/sets/CC-files/img/17.png) ![Harvest Sentinel](https://holmishire.github.io/sets/SS-files/img/12.jpg)

Some colors benefit from palette diversity—in particular, <mana-w> and <mana-b>. As shades, they often rely on accents of other colours. Here are **Blackwings' Blessing** with `color-B-pink`; **Crack in the Archives** with `color-B-yellow`; and **Knight of the Ebon Hand** with `color-B-white`.

![Blackwings' Blessing](https://holmishire.github.io/sets/SS-files/img/2.jpg) ![Crack in the Archives](https://holmishire.github.io/sets/SV-files/img/37.png) ![Knight of the Ebon Hand](https://holmishire.github.io/sets/SS-files/img/59.jpg)

Finally, the `offcolor`-tagged have intentional colour choices that extend beyond the card's own color. **Trollsbane Punk**'s red hair comes from her <mana-ur> faction; **Maiden of Crashing Tide**'s red dress comes from her <mana-r> effects; and **Whelm**'s orange fish match her mythic rarity.

![Trollsbane Punk](https://holmishire.github.io/sets/SS-files/img/16.jpg) ![Maiden of Crashing Tide](https://holmishire.github.io/sets/HG-files/img/1.png) ![Whelm](https://holmishire.github.io/sets/SV-files/img/62.png)