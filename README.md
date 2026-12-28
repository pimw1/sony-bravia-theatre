# Sony BRAVIA Theatre (`sony-bravia-theatre`)

Controls Sony BRAVIA Theatre soundbars and home theatre systems over the local network, through their control port
(TCP 33336). It needs no cloud service and no Sony account. For receivers and soundbars with Sony's Audio Control API,
see [`sony-audio`](https://github.com/Harmony-NG/harmony-ng-plugins/blob/main/sony-audio/README.md).

| Model | Status |
| --- | --- |
| BRAVIA Theatre Quad (HT-A9M2) | Tested on the real device, the only one so far |
| BRAVIA Theatre A9 (HT-A9) | Expected to work, not tested |
| BRAVIA Theatre Bar 8 (HT-A8000) | Expected to work, not tested |
| BRAVIA Theatre Bar 9 (HT-A9000) | Expected to work, not tested |

"The Quad" below is the tested model: how the others behave is not known.

| Command | What it does |
| --- | --- |
| `PowerOn`, `PowerOff` | Turn the Quad on or off, no toggle |
| `VolumeUp`, `VolumeDown` | One step, repeated while the key is held |
| `Volume` | Sets the volume, 0 to 100 |
| `InputTV` | Selects the TV (eARC) connection |
| `InputHDMI` | Selects the HDMI In connection |
| `RearLevelUp`, `RearLevelDown` | Rear speaker level, one step, -10 to 10, repeated while the key is held |
| `BassUp`, `BassDown` | Bass level, one step, -10 to 10 with a subwoofer, repeated while the key is held |
| `VoiceEnhancerOn`, `VoiceEnhancerOff` | Voice enhancer |
| `SoundFieldOn`, `SoundFieldOff` | Sound field processing |
| `NightModeOn`, `NightModeOff` | Night mode |
| `HdmiCecOn`, `HdmiCecOff` | HDMI-CEC (optional) |
| `AutoStandbyOn`, `AutoStandbyOff` | Auto standby (optional) |

A new device has all commands but the optional ones: add those from the plugin's list of commands when you need
them. A device made with the old plugin `sony-theatre-quad` (0.1.3 and older) does not get the new commands: it stays with
that plugin. See [Moving from `sony-theatre-quad`](#moving-from-sony-theatre-quad).

## Requirements

- Harmony-NG 4.1.0 or later.
- The Quad on the same network as the Hub, best with a fixed IP address (a DHCP reservation in the router).
- **External control** turned on in Sony's BRAVIA Connect app: **Settings**, **Network settings**.

## Set up the device

1. Add a device of the type **Sony BRAVIA Theatre** and enter its IP address or host name. Leave the port at
   33336.
2. Set **Where its state comes from** to **Its plugin reports it**. Without this, Harmony-NG shows no real state.
3. Under **Inputs**, add both inputs, with names of your choice: one with the command `InputTV`, one with
   `InputHDMI`.
4. Power settings: **Automatic**, **Keep powered on** off, warm-up time 1500 ms.

Everything connected to the TV comes in through **TV (eARC)**. **HDMI** is only the device on the Quad's own HDMI
input.

In an activity, let Harmony-NG turn the Quad on: add the Quad as a device, without a `PowerOn` step or a delay of
your own. Then add `InputHDMI` as a step that is done **once the device confirms it**.

## Moving from `sony-theatre-quad`

`sony-bravia-theatre` replaces `sony-theatre-quad` (0.1.3 and older). For the Hub they are two separate plugins, which
can be installed side by side. Installing the new one does not update or change the old one, and nothing moves over by
itself: existing devices and their command assignments stay with `sony-theatre-quad`. To move safely:

1. Install **Sony BRAVIA Theatre** (`sony-bravia-theatre`) next to the old plugin. Do not remove anything yet.
2. When you are ready to test the new plugin, disable the old one. Its device does not work from then on.
3. Add a new device of the type **Sony BRAVIA Theatre** and set it up as described above, with the address, state source,
   inputs and power settings of the old device. Add the optional commands again if you use them. The names of the
   commands are the same, but their key codes begin with `PLUGIN:sony-bravia-theatre:` instead of
   `PLUGIN:sony-theatre-quad:`.
4. Test power, volume, the inputs and a setting.
5. Change your activities, remote keys, favourites and screen buttons to the new device.
6. Keep the old plugin and its device until all of this has worked for a while. To go back, disable the new plugin,
   enable the old one, and change what you moved back to the old device.
7. Only then delete the old device, and after it uninstall `sony-theatre-quad`.

The Hub refuses to uninstall a plugin that a device still uses, and to delete a device that an activity or a remote key
still uses. It does not check key layers and the layouts of the web remote: look at those yourself.

## How commands behave

- A command succeeds only when a fresh read shows its result. The Quad also acknowledges commands that it ignores,
  so its `ACK` is never taken as proof.
- Commands are carried out one by one. An input behind a `PowerOn` waits for the start and then 1 second more,
  because the Quad often selects TV by itself when it starts.
- `PowerOn` keeps trying for 15 seconds, `PowerOff` for 10 seconds and an input for 4.5 seconds, also over a new
  connection. The Hub listens 5 seconds for a reply; the reported state still shows a later result.
- Inputs and volume never wake the Quad: in standby they fail with `device is in standby`.
- A later input replaces a different one that is still waiting. `PowerOff` cancels waiting inputs and volume steps.
- Off is reported only when a read confirmed it. The input is empty in standby, during a start, and for other
  sources such as Spotify, Bluetooth and AirPlay.

### Levels and other settings

- A level goes up or down by one from what the Quad says at that moment: each step reads it first, and the next step
  waits until this one is done. If it cannot be read, or keeps changing while it is read, nothing is sent and the step
  fails. At -10 and 10 a further step sends nothing and succeeds.
- A step is sent once at most. When the connection is lost right after that, the plugin only looks whether the level is
  there. A step that failed can therefore have been made: look before you send it again.
- There is no command for a certain level: buttons, remote keys and activities cannot pass a number.
- The other settings have an On and an Off command, no toggle: sent twice, the result is the same.
- They are read once when the Quad is on, 1 second after it started, and never in standby. After that the plugin
  reads one only when the Quad notifies another value, because a notification can be late, and does not poll them. After
  its own change it reads the setting back.
- Power, volume and input go first: a setting waits until none of them is left. In standby it fails with
  `device is in standby`, and `PowerOff` cancels the ones that wait. One sent between a `PowerOff` and a `PowerOn` is
  not kept for after the start: it fails as well.
- **Subwoofer**: without one, the bass level is only 0, 1 or 2. Any other level proves that there is one, and the
  plugin's log then says so. 0, 1 or 2 proves nothing. The plugin never changes the bass to find out. Without a
  subwoofer, a step below 0 or above 2 is expected to fail.
- HDMI-CEC and auto standby change only when you send their commands. Turning HDMI-CEC off may stop the TV from
  controlling the volume and power of the Quad.
- Sony's BRAVIA Connect app can keep showing the old auto standby setting after a change. Close the app fully and open
  it again to see the real one.

## Known limitations

- Harmony-NG 4.1 has no place for the levels and settings in a device's state: it does not show them. The plugin's log
  has each change.
- Not tested on real hardware: long unattended use, HDMI-CEC changing the power or input, `PowerOff` during a longer
  network outage, a start after a long standby, and the `Volume` command.
- After an outage of over 10 seconds, `PowerOff` has given up and the Quad stays on.
- A start of over 15 seconds: `PowerOn` fails.
- State is sent at most once every 1.1 seconds. After a long outage it can take about a minute to connect again.
- At most 4 Quads per Hub, and 8 waiting commands per Quad.
- The control port has no authentication or encryption: with External control on, any device on the network can
  control the Quad. Never open port 33336 to the internet.

## Build and test

This repository has the source only, no compiled plugin. With a MIPS cross compiler for the Hub's platform (`v4` or
`v4-time64`, see [harmony-ng-plugins](https://github.com/Harmony-NG/harmony-ng-plugins)) in `CC`:

```sh
mkdir -p bin
$CC -Wall -Os -s -ffunction-sections -fdata-sections -Wl,--gc-sections -Icommon sony_bravia_theatre.c -o bin/sony_bravia_theatre
```

The tests run on a Linux computer and need no Hub or Quad:

```sh
mkdir -p build
gcc -Wall -Werror -Icommon sony_bravia_theatre.c -o build/sony-bravia-theatre
python3 test_fake_quad.py build/sony-bravia-theatre build/test
```

## Tests and attribution

Power, volume and inputs were tested with version 0.1.2 on a real Hub (Harmony-NG 4.1.0, `v4-time64`) and Quad.
Version 0.2.0 adds the levels and settings, and has the new plugin name. `test_fake_quad.py` tests all of it against a
fake Quad.

The levels and settings were also tested on a real Quad, before the plugin was renamed, and all work: rear speaker
level, bass level, and On and Off of the voice enhancer, sound field, night mode, HDMI-CEC and auto standby.

Copyright (c) 2026 pimw1, MIT licence. The JSON reader is from [`onkyo-eiscp`](https://github.com/Harmony-NG/harmony-ng-plugins/tree/main/onkyo-eiscp) (by rylos), under
this repository's [LICENSE](LICENSE). The
[bravia-quad-homeassistant](https://github.com/steamEngineer/bravia-quad-homeassistant) project (MIT) was the
reference for Sony's protocol; no code was copied from it.

`common/plugin.h`, `common/events.h` and `fake_ws.py` are unchanged copies from
[harmony-ng-plugins](https://github.com/Harmony-NG/harmony-ng-plugins) (MIT, see [LICENSE](LICENSE)), by its contributors.
