`GSI` is a class for creating gamestate integration CFG files which send gamestate data to a specified server
# Constructor
## Syntax
```js
let GSI = new cs2.GSI(options);
```
## Parameters
`options`:
> An object file that contains all the options

### Options
| Option    | Default | Description                                                                        |
| --------- | ------- | ---------------------------------------------------------------------------------- |
| uri       | N/A     | Adress that data payload is sent to                                                |
| timeout   | 1.1     | Time in seconds game waits to receive OK (2XX) response before resending payload   |
| buffer    | 0.1     | The time in seconds game collects data before saying payload                       |
| throttle  | 1.0     | Time in seconds game waits after receiving OK to send next payload                 |
| heartbeat | 30.0    | Time in seconds game sends payloads even on no gamestate change, used as keepalive |
| auth      | N/A     | Object sent with payload meant to avoid MITM attacks                               |
| data      | N/A     | Array of information to send                                                       |
#### auth example
```js
{
	token: "SDa7ask2ea"
}
```
#### Data
All the headers are the strings to add to the data array and the code block is what they will send

the allplayers, bomb, phase_countdowns, and player_position types will not send data if sender is a player and not a spectator
##### provider
```json
"provider": {
	"name": "Counter-Strike: Global Offensive", //Name of game sending packets
	"appid": 730, //app id of game sending packets
	"version": "version", //version of the game sending packets
	"steamid": "steamid", //steam id of client providing info
	"timestamp": "time" //unix timestamp of client providing info
}
```
##### player_id (allplayers_id)
```json
"player": {
	"steamid": "steamid", //Steam ID of spectatee (client's if alive)
	"clan": "clanTag", //clan tag of spectatee (client's if alive)
	"name": "playerName", //name of spectatee (client's if alive)
	"observer_slot": "num", //number of currently spectated player, numbered 1-9 and wraps around to 0 for 10
	"team": "team", //team of spectatee (client's if alive)
	"activity": "activity" //"playing" if in game, "menu" if in menu, "textinput" if in console
},
"previously": {
	//previous player data
},
"added": {
	//added player data
}
```
##### player_state (allplayers_state)
```json
"player": {
	"state": {
		"health": "num", //0-100, spectatee's health (client's if alive)
		"armor": "num", //0-100, spectatee's armor (client's if alive)
		"helmet": "bool", //true/false, if spectatee has helmet (client if alive)
		"flashed": "num", //0-255, spectatee's flash alpha (client's if alive)
		"burning": "num", //0 or 255, if spectatee's burning (client's if alive)
		"money": "num", //0-16000, spectatee's current bal (client's if alive)
		"round_kills": "num", //spectatee's kill count (client's if alive)
		"round_killhs": "num", //spectatee's headshot kill count (client's if alive)
		"equip_value": "num" //monetary value of spectatee's current equipment (client's if alive)
	}
}
```
##### player_position (allplayers_position)
```json
"player": {
	"spectarget": "steamid", //steam id of specatee (client's if alive)
	"position": "x, y, z", //map coordinates of spectatee (client's if alive)
	"forward": "x, y, z", //movement coords of spectatee (client's if alive)
}
```
##### player_match_stats (allplayers_match_stats)
```json
"player": {
	"match_stats": {
		"kills": "num", //spectatee's kill count (client's if alive)
		"assists": "num", //spectatee's assist count (client's if alive)
		"deaths": "num", //spectatee's death count (client's if alive)
		"mvps": "num", //spectatees mvp count (client's if alive)
		"score": "num" //spectatee's score (client's if alive)
	}
}
```
##### player_weapons (allplayers_weapons)
```json
"player": {
	"weapons": {
		"weapon_<num>": { //num for weapon list number
			"name": "name", //internal name of spectatee's weapon (client's if alive)
			"paintkit": "name", //internal name of spectatee's skin (client's if alive)
			"type": "name", //spectatee's weapon type (client's if alive)
			"ammo_clip": "num", //current ammo in clip
			"ammo_clip_max": "num", //max ammo in clip
			"ammo_reserve": "num", //reserve ammo
			"state": "state" //"active" if equiped, "holstered if not"
		}
	}
}
```
##### bomb
```json
"bomb": {
	"state": "state", //"carried", "dropped", "planting", "planted", "defusing", "defused"
	"position": "x, y, z", //position of bomb on map
	"countdown": "time", //Regular bomb timer when planted, time until plant when planting, time until defuse when defusing
	"player": "steamID" //steamID of player carrying, planting, or defusing bomb
}
```
##### round
```json
"round": {
	"phase": "phase", //"over", "freezetime", "live"
	"win_team": "team", //"T" or "CT"
	"bomb": "state" //"planted", "exploded", or "defused"
}
```
##### phase_countdowns
```json
"phase_countdowns": {
	"phase": "phase", //warmup, live, defuse, over, freezetime
	"phase_ends_in": "time" //time till phase is over
}
```
##### map
```json
"map": {
	"mode": "mode", //casual, competitive, deathmatch, others
	"name": "mapName",
	"phase": "phase", //warmup, live, intermission
	"round": "num",
	"team_<side>": {//duplicates for sides t and ct
		"score": "score",
		"consecutive_round_losses": "num",
		"timeouts_remaining": "num",
		"matches_won_this_series": "num"
	},
	"num_matches_to_win_series": "num", //num of matches for a team to win best of x
	"current_spectators": "num", //amount of spectators
	"souvenirs_total": "num" //num of souvenirs dropped in match
}
```
##### map_round_winds
```json
"map": {
	"round_wins": {
		"<round>": "wintype", //<t/ct>_win_elimination, t_win_bomb, ct_win_defuse
		"..."
	}
}
```
# addData
adds string to data array
## Syntax
```js
GSI.addData(data);
```
### Parameters
`data`:
> String that represents data for client to send to server, see [Data](#Data)

# removeData
removes string data from array
## Syntax
```js
GSI.removeData(data);
```
### Parameters
`data`:
> String that represents data for client to send to server, see [Data](#Data)

# write
Writes Gamestate Integration CFG file, **for CS filename must start with gamestate_integration_ and be a .cfg file**
## Syntax
```js
GSI.write(path);
```
### Parameters
`path`:
> Path and filename to save GSI CFG file to