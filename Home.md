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

## Constants

<dl>
<dt><a href="#fetch">fetch</a></dt>
<dd><p>fortnite-api.js
Class to make requests to API</p>
</dd>
</dl>

<a name="FortniteAPI"></a>

## FortniteAPI
Fortnite API Class

**Kind**: global class

* [FortniteAPI](#FortniteAPI)
    * [new FortniteAPI(credentials, [config])](#new_FortniteAPI_new)
    * [.request(uri, [options])](#FortniteAPI+request) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listItems([options])](#FortniteAPI+listItems) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listChallenges([season], [options])](#FortniteAPI+listChallenges) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listUpcomingItems([options])](#FortniteAPI+listUpcomingItems) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getItemDetails(itemId, [options])](#FortniteAPI+getItemDetails) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getDailyShop([options])](#FortniteAPI+getDailyShop) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getShopVotingOptions()](#FortniteAPI+getShopVotingOptions) ⇒ <code>Promise.&lt;object&gt;</code>
    * ~~[.searchAccountId(username, [options])](#FortniteAPI+searchAccountId) ⇒ <code>Promise.&lt;object&gt;</code>~~
    * [.getGlobalPlayerStats(accountId)](#FortniteAPI+getGlobalPlayerStats) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getPlayerRecentMatches(accountId)](#FortniteAPI+getPlayerRecentMatches) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getNews([mode], [options])](#FortniteAPI+getNews) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getBattlepassRewards([season], [options])](#FortniteAPI+getBattlepassRewards) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getAchievements([options])](#FortniteAPI+getAchievements) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getTournaments([options])](#FortniteAPI+getTournaments) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getTournamentSessionDetails(windowId, [page])](#FortniteAPI+getTournamentSessionDetails) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getTournamentScores(eventId)](#FortniteAPI+getTournamentScores) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listPreviousMaps()](#FortniteAPI+listPreviousMaps) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listPreviousSeasons()](#FortniteAPI+listPreviousSeasons) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listCurrentPOI([options])](#FortniteAPI+listCurrentPOI) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getStatus()](#FortniteAPI+getStatus) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listCurrentGameModes([options])](#FortniteAPI+listCurrentGameModes) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getAccountIdByUsername(username, [options])](#FortniteAPI+getAccountIdByUsername) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getUserById(id)](#FortniteAPI+getUserById) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listUsersById([ids])](#FortniteAPI+listUsersById) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getBundles([options])](#FortniteAPI+getBundles) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listLoot([options])](#FortniteAPI+listLoot) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getLootDetails(id, [options])](#FortniteAPI+getLootDetails) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listSets([options])](#FortniteAPI+listSets) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getReplayDownloadLink(id)](#FortniteAPI+getReplayDownloadLink) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getWeaponDetails(id, [options])](#FortniteAPI+getWeaponDetails) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listWeaponSpawnChances(mode)](#FortniteAPI+listWeaponSpawnChances) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getGameModeExtendedData(mode)](#FortniteAPI+getGameModeExtendedData) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listFeaturedCreativeIslands()](#FortniteAPI+listFeaturedCreativeIslands) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.searchIsland(code)](#FortniteAPI+searchIsland) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.listFish([options])](#FortniteAPI+listFish) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getPlayerFishStats(accountId)](#FortniteAPI+getPlayerFishStats) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getMapsItems()](#FortniteAPI+getMapsItems) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getGameRadios([options])](#FortniteAPI+getGameRadios) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getRarities()](#FortniteAPI+getRarities) ⇒ <code>Promise.&lt;object&gt;</code>

<a name="new_FortniteAPI_new"></a>

### new FortniteAPI(credentials, [config])
constructor()


| Param | Type |
| --- | --- |
| credentials | <code>string</code> |
| [config] | <code>object</code> |
| [config.defaultLanguage] | <code>string</code> |

<a name="FortniteAPI+request"></a>

### fortniteAPI.request(uri, [options]) ⇒ <code>Promise.&lt;object&gt;</code>
Use node-fetch to query API

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type |
| --- | --- |
| uri | <code>string</code> |
| [options] | <code>object</code> |
| [options.method] | <code>string</code> |

<a name="FortniteAPI+listItems"></a>

### fortniteAPI.listItems([options]) ⇒ <code>Promise.&lt;object&gt;</code>
List all cosmetic items: skins, backpacks, emotes, pickaxes, sprays, etc.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+listChallenges"></a>

### fortniteAPI.listChallenges([season], [options]) ⇒ <code>Promise.&lt;object&gt;</code>
Limited time missions are available under .limited_timen under .weekly

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [season] | <code>string</code> | <code>&quot;current&quot;</code> |  |
| [options] | <code>object</code> |  |  |
| [options.lang] | <code>string</code> |  | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+listUpcomingItems"></a>

### fortniteAPI.listUpcomingItems([options]) ⇒ <code>Promise.&lt;object&gt;</code>
List upcoming cosmetic items: skins, backpacks, emotes, pickaxes.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+getItemDetails"></a>

### fortniteAPI.getItemDetails(itemId, [options]) ⇒ <code>Promise.&lt;object&gt;</code>
The ID can be found from the full list of items.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| itemId | <code>string</code> |  |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+getDailyShop"></a>

### fortniteAPI.getDailyShop([options]) ⇒ <code>Promise.&lt;object&gt;</code>
List all items currently in the shop

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr, zh-CN, zh-Hant |

<a name="FortniteAPI+getShopVotingOptions"></a>

### fortniteAPI.getShopVotingOptions() ⇒ <code>Promise.&lt;object&gt;</code>
Get options to vote for the next community shop item

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+searchAccountId"></a>

### ~~fortniteAPI.searchAccountId(username, [options]) ⇒ <code>Promise.&lt;object&gt;</code>~~
***Deprecated***

Search an account ID using a player name

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| username | <code>string</code> |  |  |
| [options] | <code>object</code> |  |  |
| [options.strict] | <code>boolean</code> | <code>true</code> | When false will return other results for similar names |
| [options.platform] | <code>string</code> | <code>&quot;\&quot;\&quot;&quot;</code> | Search for accounts not linked to an epic account: xbl or psn |

<a name="FortniteAPI+getGlobalPlayerStats"></a>

### fortniteAPI.getGlobalPlayerStats(accountId) ⇒ <code>Promise.&lt;object&gt;</code>
Get player stats, with a breakdown per platform used (mouse & keyboard, gamepad, touch)

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type |
| --- | --- |
| accountId | <code>string</code> |

<a name="FortniteAPI+getPlayerRecentMatches"></a>

### fortniteAPI.getPlayerRecentMatches(accountId) ⇒ <code>Promise.&lt;object&gt;</code>
If it's the first time you search this user, the matches list will be empty.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type |
| --- | --- |
| accountId | <code>string</code> |

<a name="FortniteAPI+getNews"></a>

### fortniteAPI.getNews([mode], [options]) ⇒ <code>Promise.&lt;object&gt;</code>
Lists the current news in Fortnite Battle Royale or Save The World

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [mode] | <code>string</code> | <code>&quot;br&quot;</code> | game mode "br" or "stw" |
| [options] | <code>object</code> |  |  |
| [options.lang] | <code>string</code> |  | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getBattlepassRewards"></a>

### fortniteAPI.getBattlepassRewards([season], [options]) ⇒ <code>Promise.&lt;object&gt;</code>
Get the list of rewards given in the Battle Pass for each season

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [season] | <code>string</code> | <code>&quot;current&quot;</code> |  |
| [options] | <code>object</code> |  |  |
| [options.lang] | <code>string</code> |  | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getAchievements"></a>

### fortniteAPI.getAchievements([options]) ⇒ <code>Promise.&lt;object&gt;</code>
Get the list of achievements

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getTournaments"></a>

### fortniteAPI.getTournaments([options]) ⇒ <code>Promise.&lt;object&gt;</code>
Get the list of tournaments

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getTournamentSessionDetails"></a>

### fortniteAPI.getTournamentSessionDetails(windowId, [page]) ⇒ <code>Promise.&lt;object&gt;</code>
Get a tournament session details: rules, payout, results

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default |
| --- | --- | --- |
| windowId | <code>string</code> |  |
| [page] | <code>Integer</code> | <code>0</code> |

<a name="FortniteAPI+getTournamentScores"></a>

### fortniteAPI.getTournamentScores(eventId) ⇒ <code>Promise.&lt;object&gt;</code>
Get the cumulative scoring for a tournament event

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| eventId | <code>string</code> | the tournament event id |

<a name="FortniteAPI+listPreviousMaps"></a>

### fortniteAPI.listPreviousMaps() ⇒ <code>Promise.&lt;object&gt;</code>
Get the list of links to the different maps

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+listPreviousSeasons"></a>

### fortniteAPI.listPreviousSeasons() ⇒ <code>Promise.&lt;object&gt;</code>
List all the season dates and patch versions associated.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+listCurrentPOI"></a>

### fortniteAPI.listCurrentPOI([options]) ⇒ <code>Promise.&lt;object&gt;</code>
Get the current games points of interest

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getStatus"></a>

### fortniteAPI.getStatus() ⇒ <code>Promise.&lt;object&gt;</code>
Get the Fortnite server status

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+listCurrentGameModes"></a>

### fortniteAPI.listCurrentGameModes([options]) ⇒ <code>Promise.&lt;object&gt;</code>
List the current game modes

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getAccountIdByUsername"></a>

### fortniteAPI.getAccountIdByUsername(username, [options]) ⇒ <code>Promise.&lt;object&gt;</code>
Get an account ID using a player name

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| username | <code>string</code> |  |  |
| [options] | <code>object</code> |  |  |
| [options.strict] | <code>boolean</code> | <code>true</code> | When false will return other results for similar names |
| [options.platform] | <code>string</code> | <code>&quot;\&quot;\&quot;&quot;</code> | Search for accounts not linked to an epic account: xbl or psn |

<a name="FortniteAPI+getUserById"></a>

### fortniteAPI.getUserById(id) ⇒ <code>Promise.&lt;object&gt;</code>
Get a user account name by their Fortnite ID

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type |
| --- | --- |
| id | <code>string</code> |

<a name="FortniteAPI+listUsersById"></a>

### fortniteAPI.listUsersById([ids]) ⇒ <code>Promise.&lt;object&gt;</code>
List user accounts by a list of ids

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Default |
| --- | --- | --- |
| [ids] | <code>Array.&lt;string&gt;</code> | <code>[]</code> |

<a name="FortniteAPI+getBundles"></a>

### fortniteAPI.getBundles([options]) ⇒ <code>Promise.&lt;object&gt;</code>
List recent bundles

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, de, es, fr, it, ja |

<a name="FortniteAPI+listLoot"></a>

### fortniteAPI.listLoot([options]) ⇒ <code>Promise.&lt;object&gt;</code>
List all loot/weapons in the game with their basic stats

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getLootDetails"></a>

### fortniteAPI.getLootDetails(id, [options]) ⇒ <code>Promise.&lt;object&gt;</code>
Get all stats for a specific loot/weapon item

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | of loot item |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+listSets"></a>

### fortniteAPI.listSets([options]) ⇒ <code>Promise.&lt;object&gt;</code>
List all the sets used by cosmetics.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getReplayDownloadLink"></a>

### fortniteAPI.getReplayDownloadLink(id) ⇒ <code>Promise.&lt;object&gt;</code>
Get creative map informations

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | of session |

<a name="FortniteAPI+getWeaponDetails"></a>

### fortniteAPI.getWeaponDetails(id, [options]) ⇒ <code>Promise.&lt;object&gt;</code>
Get all stats for a specific loot/weapon item

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | of weapon |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+listWeaponSpawnChances"></a>

### fortniteAPI.listWeaponSpawnChances(mode) ⇒ <code>Promise.&lt;object&gt;</code>
List the spawn chances for each type for a given game mode.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type |
| --- | --- |
| mode | <code>string</code> |

<a name="FortniteAPI+getGameModeExtendedData"></a>

### fortniteAPI.getGameModeExtendedData(mode) ⇒ <code>Promise.&lt;object&gt;</code>
A lot of different values, ranging from spawn % for rare chests, to number of llamas per game.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type |
| --- | --- |
| mode | <code>string</code> |

<a name="FortniteAPI+listFeaturedCreativeIslands"></a>

### fortniteAPI.listFeaturedCreativeIslands() ⇒ <code>Promise.&lt;object&gt;</code>
List the current featured islands in creative mode

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+searchIsland"></a>

### fortniteAPI.searchIsland(code) ⇒ <code>Promise.&lt;object&gt;</code>
Get all details related to a creative island

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| code | <code>string</code> | of map |

<a name="FortniteAPI+listFish"></a>

### fortniteAPI.listFish([options]) ⇒ <code>Promise.&lt;object&gt;</code>
Get the list of fish (name, description, image) as well as their minimum and maximum length

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | unknown supported languages |

<a name="FortniteAPI+getPlayerFishStats"></a>

### fortniteAPI.getPlayerFishStats(accountId) ⇒ <code>Promise.&lt;object&gt;</code>
Get the stats for a specific player: each fish caught is returned with the best length for that player

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)

| Param | Type |
| --- | --- |
| accountId | <code>string</code> |

<a name="FortniteAPI+getMapsItems"></a>

### fortniteAPI.getMapsItems() ⇒ <code>Promise.&lt;object&gt;</code>
Get items positions [NOT STABLE]

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="FortniteAPI+getGameRadios"></a>

### fortniteAPI.getGameRadios([options]) ⇒ <code>Promise.&lt;object&gt;</code>
Note: not all radios are available in all languages

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
**Premium**:

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>object</code> |  |
| [options.lang] | <code>string</code> | unknown supported languages |

<a name="FortniteAPI+getRarities"></a>

### fortniteAPI.getRarities() ⇒ <code>Promise.&lt;object&gt;</code>
Lists rarities and their associated colors

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)
<a name="fetch"></a>

## fetch
Class to make requests to API

**Kind**: global constant