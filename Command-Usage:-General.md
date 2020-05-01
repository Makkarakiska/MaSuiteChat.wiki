This is a list of commands
* Required arguments are marked with `<argument>`.
* Optional arguments are marked with `[argument]`.

***

##### `/afk` 
**Permission:** `masuitechat.afk` - permission to AFK

**Description:** To set yourself into AFK (away from keyboard mode).

***

##### `/ignore <player>` 
**Permission:** `masuitechat.ignore.player` - permission to ignore player 
 
**Arguments:**
* `player` - player to ignore 

**Description:** Player can be ignored (and unignored) by using this command.

***

##### `/nick <nick> [player]` 
**Permissions:** 
* `masuitechat.nick` - permission to set own nickname
* `masuitechat.nick.other` - permission to set someone else's nickname

**Arguments:**
* `nick` - nickname to use
* `player` optional parameter to set other player's nickname
    * **Requires** ``masuitechat.nick.other`` permission

**Description:** Set a nickname.

***

##### `/resetnick [player]` 
**Permissions:** 
* `masuitechat.nick` - permission to reset own nickname
* `masuitechat.nick.other` - permission to reset someone else's nickname

**Arguments:**
* `player` optional parameter to reset other player's nickname
    * **Requires** ``masuitechat.nick.other`` permission

**Description:** Reset own nickname to real name.

