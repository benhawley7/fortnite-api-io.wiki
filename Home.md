# fortnite-api-io
Welcome to the fortnite-api-io wiki!

This page documents the FortniteAPI class and the available methods to query the API!

## Classes

<dl>
<dt><a href="#FortniteAPI">FortniteAPI</a></dt>
<dd><p>Fortnite API Class</p>
</dd>
</dl>

<a name="FortniteAPI"></a>

## FortniteAPI
Fortnite API Class

**Kind**: global class  

* [FortniteAPI](#FortniteAPI)
    * [new FortniteAPI(credentials, [config])](#new_FortniteAPI_new)
    * [.request(uri, [options])](#FortniteAPI+request)
    * [.listItems([options])](#FortniteAPI+listItems)
    * [.listChallenges([season], [options])](#FortniteAPI+listChallenges)
    * [.listUpcomingItems([options])](#FortniteAPI+listUpcomingItems)
    * [.getItemDetails(itemId, [options])](#FortniteAPI+getItemDetails)
    * [.getDailyShop([options])](#FortniteAPI+getDailyShop)
    * [.getShopVotingOptions()](#FortniteAPI+getShopVotingOptions)
    * [.searchAccountId(username, [options])](#FortniteAPI+searchAccountId)
    * [.getGlobalPlayerStats(accountId)](#FortniteAPI+getGlobalPlayerStats)
    * [.getPlayerRecentMatches(accountId)](#FortniteAPI+getPlayerRecentMatches)
    * [.getNews([mode], [options])](#FortniteAPI+getNews)
    * [.getBattlepassRewards([season], [options])](#FortniteAPI+getBattlepassRewards)
    * [.getAchievements([options])](#FortniteAPI+getAchievements)
    * [.getTournaments()](#FortniteAPI+getTournaments)
    * [.getTournamentSessionDetails(windowId, [page])](#FortniteAPI+getTournamentSessionDetails)
    * [.listPreviousMaps()](#FortniteAPI+listPreviousMaps)
    * [.listPreviousSeasons()](#FortniteAPI+listPreviousSeasons)
    * [.listCurrentPOI()](#FortniteAPI+listCurrentPOI)
    * [.getStatus()](#FortniteAPI+getStatus)

<a name="new_FortniteAPI_new"></a>

### new FortniteAPI(credentials, [config])
constructor()


| Param | Type |
| --- | --- |
| credentials | <code>\*</code> | 
| [config] | <code>\*</code> | 
| [config.defaultLanguage] | <code>String</code> | 

<a name="FortniteAPI+request"></a>

### fortniteAPI.request(uri, [options])
request()
Use node-fetch to query API

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| uri | <code>String</code> | 
| [options] | <code>Object</code> | 
| [options.method] | <code>String</code> | 

<a name="FortniteAPI+listItems"></a>

### forntiteAPI.listItems([options])
listItems()
List all cosmetic items: skins, backpacks, emotes, pickaxes, sprays, etc.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="FortniteAPI+listChallenges"></a>

### fortniteAPI.listChallenges([season], [options])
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

### fortniteAPI.listUpcomingItems([options])
listUpcomingItems()
List upcoming cosmetic items: skins, backpacks, emotes, pickaxes.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="FortniteAPI+getItemDetails"></a>

### fortniteAPI.getItemDetails(itemId, [options])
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

### fortniteAPI.getDailyShop([options])
getDailyShop()
List all items currently in the shop

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="FortniteAPI+getShopVotingOptions"></a>

### fortniteAPI.getShopVotingOptions()
getShopVotingOptions()
Get options to vote for the next community shop item

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+searchAccountId"></a>

### fortniteAPI.searchAccountId(username, [options])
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

### fortniteAPI.getGlobalPlayerStats(accountId)
getGlobalPlayerStats()
Get player stats, with a breakdown per platform used (mouse & keyboard, gamepad, touch)

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| accountId | <code>String</code> | 

<a name="FortniteAPI+getPlayerRecentMatches"></a>

### fortniteAPI.getPlayerRecentMatches(accountId)
getPlayerRecentMatches()
List the last 25 games for a player. Some games can be grouped.
If it's the first time you search this user, the matches list will be empty.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| accountId | <code>String</code> | 

<a name="FortniteAPI+getNews"></a>

### fortniteAPI.getNews([mode], [options])
getNews()
Lists the current news in Fortnite Battle Royale or Save The World

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [mode] | <code>String</code> | <code>br</code> | game mode "br" or "stw" |
| [options] | <code>Object</code> |  |  |
| [options.lang] | <code>String</code> |  |  |

<a name="FortniteAPI+getBattlepassRewards"></a>

### fortniteAPI.getBattlepassRewards([season], [options])
getBattlepassRewards()
Get the list of rewards given in the Battle Pass for each season

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| [season] | <code>String</code> | <code>current</code> | 
| [options] | <code>Object</code> |  | 
| [options.lang] | <code>String</code> |  | 

<a name="FortniteAPI+getAchievements"></a>

### fortniteAPI.getAchievements([options])
getAchievements()
Get the list of achievements

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="FortniteAPI+getTournaments"></a>

### fortniteAPI.getTournaments()
getTournaments
Get the list of tournaments (beta)

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+getTournamentSessionDetails"></a>

### fortniteAPI.getTournamentSessionDetails(windowId, [page])
getTournamentSessionDetails()
Get a tournament session details: rules, payout, results (beta)

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| windowId | <code>String</code> |  | 
| [page] | <code>Integer</code> | <code>0</code> | 

<a name="FortniteAPI+listPreviousMaps"></a>

### fortniteAPI.listPreviousMaps()
listPreviousMaps()
Get the list of links to the different maps

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+listPreviousSeasons"></a>

### fortniteAPI.listPreviousSeasons()
listPreviousSeasons()
List all the season dates and patch versions associated.

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+listCurrentPOI"></a>

### fortniteAPI.listCurrentPOI()
listCurrentPOI()
Get the current games points of interest

**Kind**: instance method of [<code>FortniteAPI</code>](#ForntiteAPI)  
<a name="FortniteAPI+getStatus"></a>

### forntiteAPI.getStatus()
getStatus()
Get the Fortnite server status

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="fetch"></a>

<a name="FortniteAPI+listCurrentGameModes"></a>
### fortniteAPI.listCurrentGameModes()
listCurrentGameModes()
List the current game modes

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  
<a name="FortniteAPI+getAccountIdByUsername"></a>

### fortniteAPI.getAccountIdByUsername(username, [options])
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

### fortniteAPI.getUserById(id)
getUserById()
Get a user account name by their Fortnite ID

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="FortniteAPI+listUsersById"></a>

### fortniteAPI.listUsersById([ids])
listUsersById()
List user accounts by a list of ids

**Kind**: instance method of [<code>FortniteAPI</code>](#FortniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| [ids] | <code>Array.&lt;String&gt;</code> | <code>[]</code> | 

<a name="fetch"></a>