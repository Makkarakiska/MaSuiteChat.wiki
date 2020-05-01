**Configuration files on BungeeCord side**

These files are used to configure MaSuiteTeleports.

| File contents  | Location |
| ------------- | ------------- |
| General settings | [`plugins/MaSuite/chat/chat.yml`](https://github.com/masagameplay/MaSuiteChat/blob/master/src/main/resources/bungee/chat.yml) |
| Messages | [`plugins/MaSuite/chat/messages.yml`](https://github.com/masagameplay/MaSuiteChat/blob/master/src/main/resources/chat/messages.yml) |

# Index
### `chat.yml`
* [`formats`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-BungeeCord#enable-per-warp-permission)
* [`channels`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-BungeeCord#enable-per-warp-permission)
***

### `formats`
This section is used to specify the formats of the channels.

###### Example
```YAML
# Available variables for channels are: %server% %prefix% %nickname% %realname% %suffix% and %message%.
# Available variables for private messaging are: %sender_prefix% %sender_suffix% %sender_nickname% %sender_realname% %receiver_prefix% %receiver_suffix% %receiver_nickname% %receiver_realname% and %message%
# Color codes are using usual &-format
formats:
  staff: "&cStaff &7%server% %prefix% %realname% &6>&r %message%"
  global: "&7%server% %prefix% %realname% &6>&r %message%"
  server: "&fServer %prefix% %realname% &6>&r %message%"
  local: "&6Local %prefix% %realname% &6>&r %message%"
  mail: "&b%sender_realname% &6> &7%message%"
  private:
    sender: "%sender_prefix% %sender_realname% %sender_suffix%&8-> %receiver_prefix% %receiver_realname% %receiver_suffix%&6>&r %message%"
    receiver: "%sender_prefix% %sender_realname% %sender_suffix%&8-> %receiver_prefix% %receiver_realname% %receiver_suffix%&6>&r %message%"
```

***

### `channels`
This section is used to configure every server's channels
* **`prefix`** - what is the prefix in the formats
* **`localRadius`** - how large is the radius of local messages (in blocks)
* **`defaultChannel`** - what is the default channel of the server

###### Example
```YAML
channels:
  lobby:
    prefix: lobby
    localRadius: 100
    defaultChannel: server
  kitpvp:
    prefix: kitpvp
    localRadius: 100
    defaultChannel: global
```