# dps_comms

Voice chat for Qbox servers on FiveM for GTAV Enhanced.

FiveM for GTAV Enhanced replaced Mumble with a new voice system that the server controls. Scripts
written for Mumble, such as pma-voice, do not work on it as they are. This resource is voice built
on the new system.

## What it does

- **Talking distance.** Whisper, Normal and Shout. One key switches between them.
- **Radio.** Join a frequency. Everyone on it hears you while you hold the talk key.
- **Phone calls.** A private channel per call. Nobody can listen in, because only the server can
  put a player in a channel.
- **Works with scripts written for pma-voice.** It answers to pma-voice's name and to the
  pma-voice exports listed under "For other scripts" below. A phone or radio script that calls
  only those needs no change. A script that calls any other pma-voice export needs a change.

## Install

1. In `server.cfg`, turn on Enhanced's voice server. This line must come before the resource:

```cfg
voice_internal
ensure dps_comms
```

2. Do not run pma-voice as well.
3. Look for this line in the console:

```
[dps_comms] v0.1.1 ready: 3 talking distances (voice channels 0, 1, 2)
```

Needs `ox_lib`.

## Keys

Players can change both in Settings, Key Bindings, FiveM.

| Key | What it does |
|---|---|
| F11 | Next talking distance |
| Caps Lock (hold) | Talk on the radio |

## Change it

Everything is in `config.lua`: the talking distances, which one players start on, the two keys,
and `notifyRange`, the notice shown when the talking distance changes.

## Check it is working

As an admin, type `/voicetest` in game. It shows which voice channels you are in, which one you
are speaking in, your radio frequency and your phone call.

## For other scripts

Server exports, the same names pma-voice uses:

| Export | What it does |
|---|---|
| `setPlayerCall(source, callNumber)` | Put a player in a call. 0 leaves. |
| `setPlayerRadio(source, frequency)` | Put a player on a frequency. 0 leaves. |
| `setPlayerMuted(source, muted)` | Mute or unmute a player's mic everywhere |
| `addChannelCheck(frequency, check)` | Limit a frequency, for example to police only |
| `getPlayersInRadioChannel(frequency)` | Who is on a frequency |

Client exports: `setRadioChannel`, `removePlayerFromRadio`, `setMuted`, `setRadioVolume`,
`getRadioVolume`, `setCallVolume`, `getCallVolume`.

Player state, the same names pma-voice uses: `proximity` (`index`, `distance`, `mode`),
`radioChannel` and `callChannel`. 0 means none. The client event `pma-voice:radioActive` fires
with `true` or `false` when the radio key is pressed and released.

## The name

This resource was called `dps_voice` until v0.1.1. It still answers to that name, so a script
that calls `exports.dps_voice` keeps working. The name changed because DPS also has a script for
spoken NPC lines, and two things called voice was one too many.

## Known limits

- **Volume.** The new voice system has no volume control yet, so the volume exports remember the
  number and change nothing you can hear.
- **Not yet tested with two players.** The channels are checked. Sound between two players is not.
