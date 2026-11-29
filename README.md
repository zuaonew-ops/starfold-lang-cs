# Čeština pro Starfold

Jazykový plugin: české rozhraní aplikace [Starfold](https://github.com/zuaonew-ops/starfold). Jeden plugin = jeden jazyk. Angličtina a zjednodušená čínština jsou přímo v aplikaci, každý další jazyk se instaluje takhle.

## Instalace

1. Stáhni `lang-cs.js` (nebo celou složku `lang-cs/`).
2. Ve Starfoldu otevři **Více → Pluginy → Přidat** a vyber `lang-cs.js`.
3. **Více → Jazyk / Language → Čeština**.

Plugin se dá kdykoli vypnout nebo smazat v dialogu Pluginy; přežije aktualizace aplikace, protože leží ve složce s pluginy, ne v instalaci.

## Co obsahuje

- `plugin.json` — manifest (`id`: `lang-cs`, `api`: 1).
- `main.js` — kód pluginu; volá `host.i18n.registerLocale({ code: "cs", name: "Čeština", messages })`.
- `lang-cs.js` — totéž jako jeden soubor k nainstalování jedním kliknutím.

Když některý překlad chybí, Starfold zobrazí anglický text. Plugin nikdy nepřepíše angličtinu ani zjednodušenou čínštinu.

## Další jazyky

Zdroj překladu je `src/i18n/cs.ts` v [hlavním repozitáři](https://github.com/zuaonew-ops/starfold). Generátor `npm run lang:pack cs` vytvoří znovu tenhle plugin; `npm run lang:pack <kód>` udělá totéž pro jiný jazyk. Postup je popsaný v [docs/plugins.md](https://github.com/zuaonew-ops/starfold/blob/master/docs/plugins.md).

## Licence

MIT — viz [LICENSE](LICENSE).
