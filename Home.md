# fortnite-api-io
Welcome to the fortnite-api-io wiki!

This page documents the FortniteAPI class and the available methods to query the API!

Docs generated with: https://www.npmjs.com/package/jsdoc-to-markdown

## Classes

<dl>
<dt><a href="#FortniteAPI">FortniteAPI</a></dt>
<dd><p>Fortnite API Class</p>
</dd>
</dl>

## FortniteAPI
Fortnite API Class

**Kind**: global class

* [FortniteAPI](#FortniteAPI)
    * [new FortniteAPI(credentials, [config])](#new_FortniteAPI_new)
    * [.request(uri, [options])](#FortniteAPI+request) ⇒ <code>Promise</code>
    * [.listItems([options])](#FortniteAPI+listItems) ⇒ <code>Promise</code>
    * [.listChallenges([season], [options])](#FortniteAPI+listChallenges) ⇒ <code>Promise</code>
    * [.listUpcomingItems([options])](#FortniteAPI+listUpcomingItems) ⇒ <code>Promise</code>
    * [.getItemDetails(itemId, [options])](#FortniteAPI+getItemDetails) ⇒ <code>Promise</code>
    * [.getDailyShop([options])](#FortniteAPI+getDailyShop) ⇒ <code>Promise</code>
    * [.getShopVotingOptions()](#FortniteAPI+getShopVotingOptions) ⇒ <code>Promise</code>
    * ~~[.searchAccountId(username, [options])](#FortniteAPI+searchAccountId) ⇒ <code>Promise</code>~~
    * [.getGlobalPlayerStats(accountId)](#FortniteAPI+getGlobalPlayerStats) ⇒ <code>Promise</code>
    * [.getPlayerRecentMatches(accountId)](#FortniteAPI+getPlayerRecentMatches) ⇒ <code>Promise</code>
    * [.getNews([mode], [options])](#FortniteAPI+getNews) ⇒ <code>Promise</code>
    * [.getBattlepassRewards([season], [options])](#FortniteAPI+getBattlepassRewards) ⇒ <code>Promise</code>
    * [.getAchievements([options])](#FortniteAPI+getAchievements) ⇒ <code>Promise</code>
    * [.getTournaments([options])](#FortniteAPI+getTournaments) ⇒ <code>Promise</code>
    * [.getTournamentSessionDetails(windowId, [page])](#FortniteAPI+getTournamentSessionDetails) ⇒ <code>Promise</code>
    * [.listPreviousMaps()](#FortniteAPI+listPreviousMaps) ⇒ <code>Promise</code>
    * [.listPreviousSeasons()](#FortniteAPI+listPreviousSeasons) ⇒ <code>Promise</code>
    * [.listCurrentPOI([options])](#FortniteAPI+listCurrentPOI) ⇒ <code>Promise</code>
    * [.getStatus()](#FortniteAPI+getStatus) ⇒ <code>Promise</code>
    * [.listCurrentGameModes([options])](#FortniteAPI+listCurrentGameModes) ⇒ <code>Promise</code>
    * [.getAccountIdByUsername(username, [options])](#FortniteAPI+getAccountIdByUsername) ⇒ <code>Promise</code>
    * [.getUserById(id)](#FortniteAPI+getUserById) ⇒ <code>Promise</code>
    * [.listUsersById([ids])](#FortniteAPI+listUsersById) ⇒ <code>Promise</code>
    * [.getBundles([options])](#FortniteAPI+getBundles) ⇒ <code>Promise</code>
    * [.listLoot([options])](#FortniteAPI+listLoot) ⇒ <code>Promise</code>
    * [.getLootDetails(id, [options])](#FortniteAPI+getLootDetails) ⇒ <code>Promise</code>
    * [.listSets([options])](#FortniteAPI+listSets) ⇒ <code>Promise</code>
    * [.getReplayDownloadLink(id)](#FortniteAPI+getReplayDownloadLink) ⇒ <code>Promise</code>
    * [.getWeaponDetails(id, [options])](#FortniteAPI+getWeaponDetails) ⇒ <code>Promise</code>
    * [.listWeaponSpawnChances(mode)](#FortniteAPI+listWeaponSpawnChances) ⇒ <code>Promise</code>
    * [.getGameModeExtendedData(mode)](#FortniteAPI+getGameModeExtendedData) ⇒ <code>Promise</code>
    * [.listFeaturedCreativeIslands()](#FortniteAPI+listFeaturedCreativeIslands) ⇒ <code>Promise</code>
    * [.searchIsland(code)](#FortniteAPI+searchIsland) ⇒ <code>Promise</code>
    * [.listFish([options])](#FortniteAPI+listFish) ⇒ <code>Promise</code>
    * [.getPlayerFishStats(accountId)](#FortniteAPI+getPlayerFishStats) ⇒ <code>Promise</code>

<a name="new_FortniteAPI_new"></a>

### new FortniteAPI(credentials, [config])
constructor()


| Param | Type |
| --- | --- |
| credentials | <code>String</code> |
| [config] | <code>Object</code> |
| [config.defaultLanguage] | <code>String</code> |

<a name="FortniteAPI+request"></a>

### fortniteAPI.request(uri, [options]) ⇒ <code>Promise</code>
Use node-fetch to query API

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type |
| --- | --- |
| uri | <code>String</code> |
| [options] | <code>Object</code> |
| [options.method] | <code>String</code> |

<a name="FortniteAPI+listItems"></a>

### fortniteAPI.listItems([options]) ⇒ <code>Promise</code>
List all cosmetic items: skins, backpacks, emotes, pickaxes, sprays, etc.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+listChallenges"></a>

### fortniteAPI.listChallenges([season], [options]) ⇒ <code>Promise</code>
Limited time missions are available under .limited_timen under .weekly

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [season] | <code>String</code> | <code>current</code> |  |
| [options] | <code>Object</code> |  |  |
| [options.lang] | <code>String</code> |  | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+listUpcomingItems"></a>

### fortniteAPI.listUpcomingItems([options]) ⇒ <code>Promise</code>
List upcoming cosmetic items: skins, backpacks, emotes, pickaxes.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+getItemDetails"></a>

### fortniteAPI.getItemDetails(itemId, [options]) ⇒ <code>Promise</code>
The ID can be found from the full list of items.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| itemId | <code>String</code> |  |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+getDailyShop"></a>

### fortniteAPI.getDailyShop([options]) ⇒ <code>Promise</code>
List all items currently in the shop

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+getShopVotingOptions"></a>

### fortniteAPI.getShopVotingOptions() ⇒ <code>Promise</code>
Get options to vote for the next community shop item

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+searchAccountId"></a>

### ~~fortniteAPI.searchAccountId(username, [options]) ⇒ <code>Promise</code>~~
***Deprecated***

Search an account ID using a player name

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| username | <code>String</code> |  |  |
| [options] | <code>Object</code> |  |  |
| [options.strict] | <code>Boolean</code> | <code>true</code> | When false will return other results for similar names |
| [options.platform] | <code>String</code> | <code>&quot;&quot;</code> | Search for accounts not linked to an epic account: xbl or psn |

<a name="FortniteAPI+getGlobalPlayerStats"></a>

### fortniteAPI.getGlobalPlayerStats(accountId) ⇒ <code>Promise</code>
Get player stats, with a breakdown per platform used (mouse & keyboard, gamepad, touch)

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| accountId | <code>String</code> |

<a name="FortniteAPI+getPlayerRecentMatches"></a>

### fortniteAPI.getPlayerRecentMatches(accountId) ⇒ <code>Promise</code>
If it's the first time you search this user, the matches list will be empty.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type |
| --- | --- |
| accountId | <code>String</code> |

<a name="FortniteAPI+getNews"></a>

### fortniteAPI.getNews([mode], [options]) ⇒ <code>Promise</code>
Lists the current news in Fortnite Battle Royale or Save The World

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [mode] | <code>String</code> | <code>br</code> | game mode "br" or "stw" |
| [options] | <code>Object</code> |  |  |
| [options.lang] | <code>String</code> |  | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getBattlepassRewards"></a>

### fortniteAPI.getBattlepassRewards([season], [options]) ⇒ <code>Promise</code>
Get the list of rewards given in the Battle Pass for each season

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [season] | <code>String</code> | <code>current</code> |  |
| [options] | <code>Object</code> |  |  |
| [options.lang] | <code>String</code> |  | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getAchievements"></a>

### fortniteAPI.getAchievements([options]) ⇒ <code>Promise</code>
Get the list of achievements

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getTournaments"></a>

### fortniteAPI.getTournaments([options]) ⇒ <code>Promise</code>
Get the list of tournaments

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getTournamentSessionDetails"></a>

### fortniteAPI.getTournamentSessionDetails(windowId, [page]) ⇒ <code>Promise</code>
Get a tournament session details: rules, payout, results

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default |
| --- | --- | --- |
| windowId | <code>String</code> |  |
| [page] | <code>Integer</code> | <code>0</code> |

<a name="FortniteAPI+listPreviousMaps"></a>

### fortniteAPI.listPreviousMaps() ⇒ <code>Promise</code>
Get the list of links to the different maps

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+listPreviousSeasons"></a>

### fortniteAPI.listPreviousSeasons() ⇒ <code>Promise</code>
List all the season dates and patch versions associated.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+listCurrentPOI"></a>

### fortniteAPI.listCurrentPOI([options]) ⇒ <code>Promise</code>
Get the current games points of interest

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getStatus"></a>

### fortniteAPI.getStatus() ⇒ <code>Promise</code>
Get the Fortnite server status

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+listCurrentGameModes"></a>

### fortniteAPI.listCurrentGameModes([options]) ⇒ <code>Promise</code>
List the current game modes

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getAccountIdByUsername"></a>

### fortniteAPI.getAccountIdByUsername(username, [options]) ⇒ <code>Promise</code>
Get an account ID using a player name

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| username | <code>String</code> |  |  |
| [options] | <code>Object</code> |  |  |
| [options.strict] | <code>Boolean</code> | <code>true</code> | When false will return other results for similar names |
| [options.platform] | <code>String</code> | <code>&quot;&quot;</code> | Search for accounts not linked to an epic account: xbl or psn |

<a name="FortniteAPI+getUserById"></a>

### fortniteAPI.getUserById(id) ⇒ <code>Promise</code>
Get a user account name by their Fortnite ID

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type |
| --- | --- |
| id | <code>String</code> |

<a name="FortniteAPI+listUsersById"></a>

### fortniteAPI.listUsersById([ids]) ⇒ <code>Promise</code>
List user accounts by a list of ids

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default |
| --- | --- | --- |
| [ids] | <code>Array.&lt;String&gt;</code> | <code>[]</code> |

<a name="FortniteAPI+getBundles"></a>

### fortniteAPI.getBundles([options]) ⇒ <code>Promise</code>
List recent bundles

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, de, es, fr, it, ja |

<a name="FortniteAPI+listLoot"></a>

### fortniteAPI.listLoot([options]) ⇒ <code>Promise</code>
List all loot/weapons in the game with their basic stats

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getLootDetails"></a>

### fortniteAPI.getLootDetails(id, [options]) ⇒ <code>Promise</code>
Get all stats for a specific loot/weapon item

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type | Description |
| --- | --- | --- |
| id | <code>String</code> | of loot item |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+listSets"></a>

### fortniteAPI.listSets([options]) ⇒ <code>Promise</code>
List all the sets used by cosmetics.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getReplayDownloadLink"></a>

### fortniteAPI.getReplayDownloadLink(id) ⇒ <code>Promise</code>
Get creative map informations

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type | Description |
| --- | --- | --- |
| id | <code>String</code> | of session |

<a name="FortniteAPI+getWeaponDetails"></a>

### fortniteAPI.getWeaponDetails(id, [options]) ⇒ <code>Promise</code>
Get all stats for a specific loot/weapon item

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type | Description |
| --- | --- | --- |
| id | <code>String</code> | of weapon |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+listWeaponSpawnChances"></a>

### fortniteAPI.listWeaponSpawnChances(mode) ⇒ <code>Promise</code>
List the spawn chances for each type for a given game mode.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type |
| --- | --- |
| mode | <code>String</code> |

<a name="FortniteAPI+getGameModeExtendedData"></a>

### fortniteAPI.getGameModeExtendedData(mode) ⇒ <code>Promise</code>
A lot of different values, ranging from spawn % for rare chests, to number of llamas per game.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type |
| --- | --- |
| mode | <code>String</code> |

<a name="FortniteAPI+listFeaturedCreativeIslands"></a>

### fortniteAPI.listFeaturedCreativeIslands() ⇒ <code>Promise</code>
List the current featured islands in creative mode

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+searchIsland"></a>

### fortniteAPI.searchIsland(code) ⇒ <code>Promise</code>
Get all details related to a creative island

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| code | <code>String</code> | of map |

<a name="FortniteAPI+listFish"></a>

### fortniteAPI.listFish([options]) ⇒ <code>Promise</code>
Get the list of fish (name, description, image) as well as their minimum and maximum length

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | unknown supported languages |

<a name="FortniteAPI+getPlayerFishStats"></a>

### fortniteAPI.getPlayerFishStats(accountId) ⇒ <code>Promise</code>
Get the stats for a specific player: each fish caught is returned with the best length for that player

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type |
| --- | --- |
| accountId | <code>String</code> |

<a name="fetch"></a>

## fetch
Class to make requests to API

**Kind**: global constant