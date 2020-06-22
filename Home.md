# fortnite-api-io
Welcome to the fortnite-api-io wiki!

This page documents the FortniteAPI class and the available methods to query the API!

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
    * [.getTournaments()](#FortniteAPI+getTournaments) ⇒ <code>Promise</code>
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
request()
Use node-fetch to query API

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| uri | <code>String</code> | 
| [options] | <code>Object</code> | 
| [options.method] | <code>String</code> | 

<a name="FortniteAPI+listItems"></a>

### fortniteAPI.listItems([options]) ⇒ <code>Promise</code>
listItems()
List all cosmetic items: skins, backpacks, emotes, pickaxes, sprays, etc.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="FortniteAPI+listChallenges"></a>

### fortniteAPI.listChallenges([season], [options]) ⇒ <code>Promise</code>
listChallenges()
List all challenges as well as rewards (xp, stars, cosmetics).
Weekly challenges/missions are available for each season under .weekly
Limited time missions are available under .limited_time

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| [season] | <code>String</code> | <code>current</code> | 
| [options] | <code>Object</code> |  | 
| [options.lang] | <code>String</code> |  | 

<a name="FortniteAPI+listUpcomingItems"></a>

### fortniteAPI.listUpcomingItems([options]) ⇒ <code>Promise</code>
listUpcomingItems()
List upcoming cosmetic items: skins, backpacks, emotes, pickaxes.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="FortniteAPI+getItemDetails"></a>

### fortniteAPI.getItemDetails(itemId, [options]) ⇒ <code>Promise</code>
getItemDetails()
Get all available details about an item.
The ID can be found from the full list of items.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| itemId | <code>String</code> | 
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="FortniteAPI+getDailyShop"></a>

### fortniteAPI.getDailyShop([options]) ⇒ <code>Promise</code>
getDailyShop()
List all items currently in the shop

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="FortniteAPI+getShopVotingOptions"></a>

### fortniteAPI.getShopVotingOptions() ⇒ <code>Promise</code>
getShopVotingOptions()
Get options to vote for the next community shop item

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+searchAccountId"></a>

### ~~fortniteAPI.searchAccountId(username, [options]) ⇒ <code>Promise</code>~~
***Deprecated***

searchAccountId()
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
getGlobalPlayerStats()
Get player stats, with a breakdown per platform used (mouse & keyboard, gamepad, touch)

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| accountId | <code>String</code> | 

<a name="FortniteAPI+getPlayerRecentMatches"></a>

### fortniteAPI.getPlayerRecentMatches(accountId) ⇒ <code>Promise</code>
getPlayerRecentMatches()
List the last 25 games for a player. Some games can be grouped.
If it's the first time you search this user, the matches list will be empty.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| accountId | <code>String</code> | 

<a name="FortniteAPI+getNews"></a>

### fortniteAPI.getNews([mode], [options]) ⇒ <code>Promise</code>
getNews()
Lists the current news in Fortnite Battle Royale or Save The World

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [mode] | <code>String</code> | <code>br</code> | game mode "br" or "stw" |
| [options] | <code>Object</code> |  |  |
| [options.lang] | <code>String</code> |  |  |

<a name="FortniteAPI+getBattlepassRewards"></a>

### fortniteAPI.getBattlepassRewards([season], [options]) ⇒ <code>Promise</code>
getBattlepassRewards()
Get the list of rewards given in the Battle Pass for each season

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| [season] | <code>String</code> | <code>current</code> | 
| [options] | <code>Object</code> |  | 
| [options.lang] | <code>String</code> |  | 

<a name="FortniteAPI+getAchievements"></a>

### fortniteAPI.getAchievements([options]) ⇒ <code>Promise</code>
getAchievements()
Get the list of achievements

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="FortniteAPI+getTournaments"></a>

### fortniteAPI.getTournaments() ⇒ <code>Promise</code>
getTournaments
Get the list of tournaments (beta)

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+getTournamentSessionDetails"></a>

### fortniteAPI.getTournamentSessionDetails(windowId, [page]) ⇒ <code>Promise</code>
getTournamentSessionDetails()
Get a tournament session details: rules, payout, results (beta)

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| windowId | <code>String</code> |  | 
| [page] | <code>Integer</code> | <code>0</code> | 

<a name="FortniteAPI+listPreviousMaps"></a>

### fortniteAPI.listPreviousMaps() ⇒ <code>Promise</code>
listPreviousMaps()
Get the list of links to the different maps

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+listPreviousSeasons"></a>

### fortniteAPI.listPreviousSeasons() ⇒ <code>Promise</code>
listPreviousSeasons()
List all the season dates and patch versions associated.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+listCurrentPOI"></a>

### fortniteAPI.listCurrentPOI([options]) ⇒ <code>Promise</code>
listCurrentPOI()
Get the current games points of interest

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getStatus"></a>

### fortniteAPI.getStatus() ⇒ <code>Promise</code>
getStatus()
Get the Fortnite server status

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+listCurrentGameModes"></a>

### fortniteAPI.listCurrentGameModes([options]) ⇒ <code>Promise</code>
listCurrentGameModes()
List the current game modes

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getAccountIdByUsername"></a>

### fortniteAPI.getAccountIdByUsername(username, [options]) ⇒ <code>Promise</code>
getAccountIdByUsername()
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
getUserById()
Get a user account name by their Fortnite ID

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="FortniteAPI+listUsersById"></a>

### fortniteAPI.listUsersById([ids]) ⇒ <code>Promise</code>
listUsersById()
List user accounts by a list of ids

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| [ids] | <code>Array.&lt;String&gt;</code> | <code>[]</code> | 

<a name="FortniteAPI+getBundles"></a>

### fortniteAPI.getBundles([options]) ⇒ <code>Promise</code>
getBundles()
List recent bundles

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
**Premium**:   

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, de, es, fr, it, ja |

<a name="FortniteAPI+listLoot"></a>

### fortniteAPI.listLoot([options]) ⇒ <code>Promise</code>
listLoot()
List all loot/weapons in the game with their basic stats

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="FortniteAPI+getLootDetails"></a>

### fortniteAPI.getLootDetails(id, [options]) ⇒ <code>Promise</code>
getLootDetails()
Get all stats for a specific loot/weapon item

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
**Premium**:   

| Param | Type | Description |
| --- | --- | --- |
| id | <code>String</code> | of loot item |
| [options] | <code>Object</code> |  |
| [options.lang] | <code>String</code> | en, ar, de, es, es-419, fr, it, ja, ko, pl, pt-BR, ru, tr |

<a name="fetch"></a>

## fetch
fortnite-api.js
Class to make requests to API

**Kind**: global constant 