# The Base Functions Quickly Explained

_* non-mandatory-input (you can leave these blank)_

_**Pr** Uses Promise_


***


`backendClientsReload()`
> reloads all clients on the server

`mainEvent(client|Object, userName|string)`
> base function which is used for lol-rankify.

`lolIgnore()`
> toggle function for the !lolignore command which writes the uid followed by a string and a value to the sinusbot store.
> key: `uid_lolignoreme` value: `true` .
> if toggled removes the key & value from store.

`delay(ms|number)`
> a simple delay function with a promise that passes the resolve(value) through.

`interval()`
> contains the code that is executed on an interval. Does not set up an interval by itsself.

`summonerNotInGame(client|Object)`
> Pr. explanatory promise function for --> simpleServerGroupRemove().

`summonerInGame(client|Object)`
> Pr. explanatory promise function for --> addServerGroupRanked()

`checkResult(client|Object, result|Object)`
> Pr. checks if result Object is empty and executes summonerInGame() or if empty summonerNotInGame().

`checkInGameStatus(client|Object)`
> Pr. Checks if a user is in-game based on the provided summoner name.

`compareServerGroups(serverGroupList|Array, groupIDsArray|Array, currentGroup|string, client|Object)`
> compares both arrays -> serverGroupList and groupIDsArray against each other to find the group to remove.

`checkLaneStats(parsed|Object, client|Object)`
> Pr. Tries to calculate the most used lane based on a object that contains the roles. Counts each role and tries to identify the lane based on the count. Then assigns the appropriate lane role or sends a message (to the user) that it could not be calculated.

`checkSummonerLevel(groupIDsArray|Array, level|number, client|Object, *request|Object)`
> Pr. Assigns a level-servergroup to the client based on the level that is passes to it. Checks if there is a level-servergroup assigned that doesn't match the current level and removes it. Then adds the correct level-servergroup.

`compareLocalGroups(parsed|Object, currentGroups|Object, groupArrayIDs|Array, groupNamesArray|Array, newGroupName|string, client|Object)`
> Pr. Compares the local/TS3-server Groups to the client groups. Then adds/removes the servergroup/s.

`compareGroup(parsed|Object, currentGroup|string, theNewGroupIdArray|Array, theNewGroupNameArray|Array, newGroupName|string, client|Object)`
> Pr. 

`addServerGroupRanked(client|Object, group|number)`
> Pr. Adds a servergroup to client if it isn't already assigned.

`simpleServerGroupRemove(client|Object, groupToRemove|number)`
> Pr. simplified version of removeServerGroupRanked(). Used to remove a servergroup from a client.

`makeRequest(url|string, *method|string, *datatype|string, *timeout|number, *prevent_push_array|Boolean(true|false))`
> Pr. used for API requests. Returns a JSON Object parsed which then can be further used.