---
type: ReferenceGuide
title: "Yixing Teapot and Tea Pairing: Data Reference"
description: "A two-way tea-to-clay and clay-to-tea reference with form directions and shared-pot rules."
source_reference: "https://dxyzisha.com/yixing-teapot-tea-pairing"
locale: "en-US"
tags: [yixing-teapot, tea-pairing, brewing, data]
last_updated: "2026-12-25"
---

# Yixing Teapot and Tea Pairing: Data Reference

Pair tea and pot by the work the leaf needs from heat, pore structure, and form. The table is a starting route, not a ban list: use the tea row to choose a clay and body direction, then read the reverse lookup to compare a pot already in hand. The same pairing records are available as [JSON data](../data/tea-pairing.json).

## Tea to pot

| Tea profile | First clay choices | Alternative | Body direction | Pairing logic |
| --- | --- | --- | --- | --- |
| **Green and yellow tea** | Duanni, Lvni | — | Low, wide body and mouth | Faster heat release suits tender leaves and open leaves. |
| **Young white tea** | Duanni, Lvni | — | Wide mouth, flatter body | Gives large leaves room and releases heat more readily. |
| **Aged white tea** | Zini | — | Taller body | Holds heat for longer steeps or boiling. |
| **Light oolong** | Hongni, Duanni | Lvni | Round body | Concentrates aroma while leaving room for the leaves. |
| **Roasted oolong and Yancha** | Zini, Hongni | Duanni (Jiangpo) | Round or tall body | Retains heat for roasted and more developed profiles. |
| **Dancong** | Zhuni, Hongni | Duanni (Jiangpo), Zini | Round or tall body | A denser body concentrates high aroma; Zhuni is a common first pairing. |
| **Black tea** | Hongni, Zini | Duanni | Round or tall body | Holds warmth and gathers fine aromatics. |
| **Raw puerh** | Zini (Dicaoqing), Duanni | Hongni | Round or tall body | A common route for layered, evolving infusions. |
| **Ripe puerh and dark tea** | Zini | Hongni for ripe puerh | Taller body | Sustained heat supports deeper, longer infusions. |

## Pot to tea

| Clay direction | Teas to try first | What drives the pairing |
| --- | --- | --- |
| **Duanni and Lvni** | Green, yellow, and young white tea | More open pores and quicker heat release suit tender leaves and fresh profiles. |
| **Duanni** | Light oolong and raw puerh | Its grain and pore character suit these profiles as well as fresh tea. |
| **Hongni and Zhuni** | Light oolong, Dancong, black tea, roasted oolong, and Yancha | Denser bodies hold and concentrate floral and fine aromatics. |
| **Zini** | Raw and ripe puerh, dark tea, roasted oolong, and aged white tea | Steadier heat supports more developed or longer infusions. |
| **Dicaoqing** | Raw puerh | A common Zini direction for raw puerh. |
| **Duanni (Jiangpo)** | Yancha, Dancong, and roasted oolong | An alternative when a pot needs to serve more than one roasted profile. |

Water, leaf quantity, temperature, and steeping time all change the cup. If the first choice is unavailable, choose the alternative and adjust the brew.

## One pot, one tea: group by aroma

| Relationship between teas | Shared-pot direction |
| --- | --- |
| Similar oxidation, roast, and aroma profiles | A shared pot can work; different tea names do not automatically mean different pot groups. |
| Fresh tea with heavily roasted tea, or lightly oxidized tea with highly oxidized tea | Keep separate when possible; the heavier retained aroma can cover the lighter one. |
| More open-pored body with stronger adsorption | Keep to a narrower aroma profile; carryover is more noticeable. |
| Densely fired body with weaker adsorption | More tolerant of occasional changes, while old aromas still accumulate with use. |

After changing tea, rinse with hot water and observe the first infusions. A fading trace of the former aroma is a transition; a persistent old aroma means the wall is still carrying the previous tea. Rinsing clears surface residue, not aromatic compounds already held in the pores.

## Data fields

Each JSON record describes one tea profile with a primary clay, alternatives, body direction, and pairing logic. The clay-to-tea view reverses the same pairings. Shared-pot rules are separate because they describe compatibility between tea profiles, not a single clay recommendation.

## Further reading

- [Best Tea for a Yixing Teapot](https://dxyzisha.com/yixing-teapot-tea-pairing)
- [One Pot, One Tea: mechanism and use](https://dxyzisha.com/one-pot-one-tea)
