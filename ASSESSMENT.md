# CRDEnhanced assessment

Reviewed 2026-12-22 against `64cc008b685783585d313016e5149970ab46353a`. Static review only.

Userscripts that add on-screen keyboard and touchpad layout modes (float, split, landscape and similar) to a browser-based remote desktop client, plus standalone console snippets for arrow keys, modifier key swaps, custom modifier icons, toolbar keyboard settings and a resolution picker. Three largely duplicated userscript variants exist, the newest an experimental landscape layout with the touchpad at the bottom, and the snippets are not wired into any userscript. There is no README or tests, and the Chrome and Firefox extension folders contain only placeholders.

## Evidence

- `tampermonkey/crde.js`
- `tampermonkey/crde_yinyang.js`
- `tampermonkey/crde_yinyang_bottom.js`
- `scripts/arrowKeys_toolbarKB_merged.js`
- `scripts/showResolutions.js`
- `chrome_extension/.placeholder`
- `firefox_extension/.placeholder`

## Initial suggestions

- [Consolidate the three userscript variants into one](cards/55ca91b2-ffc5-5fc5-b96c-74a6ffa33cc4.md)
- [Integrate standalone console snippets into the userscript](cards/5176e37d-d7f3-5a4b-9c4c-d721cd4a8e12.md)
- [Package as Chrome and Firefox extensions](cards/999da431-4623-5d63-9a16-3bdc5d3c818d.md)
- [Write a README covering install and layout modes](cards/969551d1-2333-53ab-961c-aaceaaf585d2.md)
