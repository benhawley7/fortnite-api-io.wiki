# fortnite-api-io
Welcome to the fortnite-api-io wiki!

This page documents the FortniteAPI class and the available methods to query the API!

## Classes

<dl>
<dt><a href="#ForniteAPI">ForniteAPI</a></dt>
<dd><p>Fortnite API Class</p>
</dd>
</dl>

<a name="ForniteAPI"></a>

## ForniteAPI
Fortnite API Class

**Kind**: global class  

* [ForniteAPI](#ForniteAPI)
    * [new ForniteAPI(credentials, [config])](#new_ForniteAPI_new)
    * [.request(uri, [options])](#ForniteAPI+request)
    * [.listItems([options])](#ForniteAPI+listItems)
    * [.listChallenges([season], [options])](#ForniteAPI+listChallenges)
    * [.listUpcomingItems([options])](#ForniteAPI+listUpcomingItems)
    * [.getItemDetails(itemId, [options])](#ForniteAPI+getItemDetails)
    * [.getDailyShop([options])](#ForniteAPI+getDailyShop)
    * [.getShopVotingOptions()](#ForniteAPI+getShopVotingOptions)
    * [.searchAccountId(username, [options])](#ForniteAPI+searchAccountId)
    * [.getGlobalPlayerStats(accountId)](#ForniteAPI+getGlobalPlayerStats)
    * [.getPlayerRecentMatches(accountId)](#ForniteAPI+getPlayerRecentMatches)
    * [.getNews([mode], [options])](#ForniteAPI+getNews)
    * [.getBattlepassRewards([season], [options])](#ForniteAPI+getBattlepassRewards)
    * [.getAchievements([options])](#ForniteAPI+getAchievements)
    * [.getTournaments()](#ForniteAPI+getTournaments)
    * [.getTournamentSessionDetails(windowId, [page])](#ForniteAPI+getTournamentSessionDetails)
    * [.listPreviousMaps()](#ForniteAPI+listPreviousMaps)
    * [.listPreviousSeasons()](#ForniteAPI+listPreviousSeasons)
    * [.listCurrentPOI()](#ForniteAPI+listCurrentPOI)
    * [.getStatus()](#ForniteAPI+getStatus)

<a name="new_ForniteAPI_new"></a>

### new ForniteAPI(credentials, [config])
constructor()


| Param | Type |
| --- | --- |
| credentials | <code>\*</code> | 
| [config] | <code>\*</code> | 
| [config.defaultLanguage] | <code>String</code> | 

<a name="ForniteAPI+request"></a>

### forniteAPI.request(uri, [options])
request()
Use node-fetch to query API

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type |
| --- | --- |
| uri | <code>String</code> | 
| [options] | <code>Object</code> | 
| [options.method] | <code>String</code> | 

<a name="ForniteAPI+listItems"></a>

### forniteAPI.listItems([options])
listItems()
List all cosmetic items: skins, backpacks, emotes, pickaxes, sprays, etc.

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="ForniteAPI+listChallenges"></a>

### forniteAPI.listChallenges([season], [options])
listChallenges()
List all challenges as well as rewards (xp, stars, cosmetics).
Weekly challenges/missions are available for each season under .weekly
Limited time missions are available under .limited_time

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| [season] | <code>String</code> | <code>current</code> | 
| [options] | <code>Object</code> |  | 
| [options.lang] | <code>String</code> |  | 

<a name="ForniteAPI+listUpcomingItems"></a>

### forniteAPI.listUpcomingItems([options])
listUpcomingItems()
List upcoming cosmetic items: skins, backpacks, emotes, pickaxes.

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="ForniteAPI+getItemDetails"></a>

### forniteAPI.getItemDetails(itemId, [options])
getItemDetails()
Get all available details about an item.
The ID can be found from the full list of items.

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type |
| --- | --- |
| itemId | <code>String</code> | 
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="ForniteAPI+getDailyShop"></a>

### forniteAPI.getDailyShop([options])
getDailyShop()
List all items currently in the shop

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="ForniteAPI+getShopVotingOptions"></a>

### forniteAPI.getShopVotingOptions()
getShopVotingOptions()
Get options to vote for the next community shop item

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  
<a name="ForniteAPI+searchAccountId"></a>

### forniteAPI.searchAccountId(username, [options])
searchAccountId()
Search an account ID using a player name

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| username | <code>String</code> |  |  |
| [options] | <code>Object</code> |  |  |
| [options.strict] | <code>Boolean</code> | <code>true</code> | When false will return other results for similar names |
| [options.platform] | <code>Boolean</code> | <code>&quot;&quot;</code> | Search for accounts not linked to an epic account: xbl or psn |

<a name="ForniteAPI+getGlobalPlayerStats"></a>

### forniteAPI.getGlobalPlayerStats(accountId)
getGlobalPlayerStats()
Get player stats, with a breakdown per platform used (mouse & keyboard, gamepad, touch)

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type |
| --- | --- |
| accountId | <code>String</code> | 

<a name="ForniteAPI+getPlayerRecentMatches"></a>

### forniteAPI.getPlayerRecentMatches(accountId)
getPlayerRecentMatches()
List the last 25 games for a player. Some games can be grouped.
If it's the first time you search this user, the matches list will be empty.

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type |
| --- | --- |
| accountId | <code>String</code> | 

<a name="ForniteAPI+getNews"></a>

### forniteAPI.getNews([mode], [options])
getNews()
Lists the current news in Fortnite Battle Royale or Save The World

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [mode] | <code>String</code> | <code>br</code> | game mode "br" or "stw" |
| [options] | <code>Object</code> |  |  |
| [options.lang] | <code>String</code> |  |  |

<a name="ForniteAPI+getBattlepassRewards"></a>

### forniteAPI.getBattlepassRewards([season], [options])
getBattlepassRewards()
Get the list of rewards given in the Battle Pass for each season

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| [season] | <code>String</code> | <code>current</code> | 
| [options] | <code>Object</code> |  | 
| [options.lang] | <code>String</code> |  | 

<a name="ForniteAPI+getAchievements"></a>

### forniteAPI.getAchievements([options])
getAchievements()
Get the list of achievements

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.lang] | <code>String</code> | 

<a name="ForniteAPI+getTournaments"></a>

### forniteAPI.getTournaments()
getTournaments
Get the list of tournaments (beta)

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  
<a name="ForniteAPI+getTournamentSessionDetails"></a>

### forniteAPI.getTournamentSessionDetails(windowId, [page])
getTournamentSessionDetails()
Get a tournament session details: rules, payout, results (beta)

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| windowId | <code>String</code> |  | 
| [page] | <code>Integer</code> | <code>0</code> | 

<a name="ForniteAPI+listPreviousMaps"></a>

### forniteAPI.listPreviousMaps()
listPreviousMaps()
Get the list of links to the different maps

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  
<a name="ForniteAPI+listPreviousSeasons"></a>

### forniteAPI.listPreviousSeasons()
listPreviousSeasons()
List all the season dates and patch versions associated.

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  
<a name="ForniteAPI+listCurrentPOI"></a>

### forniteAPI.listCurrentPOI()
listCurrentPOI()
Get the current games points of interest

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  
<a name="ForniteAPI+getStatus"></a>

### forniteAPI.getStatus()
getStatus()
Get the Fortnite server status

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  
<a name="fetch"></a>

<a name="ForniteAPI+listCurrentGameModes"></a>
### forniteAPI.listCurrentGameModes()
listCurrentGameModes()
List the current game modes

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  
<a name="ForniteAPI+getAccountIdByUsername"></a>

### forniteAPI.getAccountIdByUsername(username, [options])
getAccountIdByUsername()
Get an account ID using a player name

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| username | <code>String</code> |  |  |
| [options] | <code>Object</code> |  |  |
| [options.strict] | <code>Boolean</code> | <code>true</code> | When false will return other results for similar names |
| [options.platform] | <code>Boolean</code> | <code>&quot;&quot;</code> | Search for accounts not linked to an epic account: xbl or psn |

<a name="ForniteAPI+getUserById"></a>

### forniteAPI.getUserById(id)
getUserById()
Get a user account name by their Fortnite ID

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="ForniteAPI+listUsersById"></a>

### forniteAPI.listUsersById([ids])
listUsersById()
List user accounts by a list of ids

**Kind**: instance method of [<code>ForniteAPI</code>](#ForniteAPI)  

| Param | Type | Default |
| --- | --- | --- |
| [ids] | <code>Array.&lt;String&gt;</code> | <code>[]</code> | 

<a name="fetch"></a>