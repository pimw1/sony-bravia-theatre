# Sony BRAVIA Theatre for Harmony-NG

Control Sony BRAVIA Theatre soundbars and home theatre systems. Tested on the Sony BRAVIA Theatre Quad (HT-A9M2), with expected compatibility for BRAVIA Theatre A9, BRAVIA Theatre Bar 8 and BRAVIA Theatre Bar 9. Uses local TCP control port 33336, with live state.

`sony-bravia-theatre` is a plugin for [Harmony-NG](https://github.com/Harmony-NG/harmony-ng).

- [Supported hardware](#supported-hardware)
- [Commands](#commands)
- [Requirements](#requirements)
- [Installation](#installation)
- [Set up the device](#set-up-the-device)
- [How it behaves](#how-it-behaves)
- [Limitations and security](#limitations-and-security)
- [Build and test](#build-and-test)
- [Acknowledgements](#acknowledgements)
- [Licence](#licence)

## Supported hardware

| Model | Status |
| --- | --- |
| BRAVIA Theatre Quad (HT-A9M2) | Tested on the real device |
| BRAVIA Theatre A9 (HT-A9) | Expected to work, not tested |
| BRAVIA Theatre Bar 8 (HT-A8000) | Expected to work, not tested |
| BRAVIA Theatre Bar 9 (HT-A9000) | Expected to work, not tested |

See below the supported commands.

## Commands

A new device has all **Default** commands. **Optional** commands are not on it until you add them from the plugin's
catalogue, in the device's list of commands.

| Command | What it does | Availability |
| --- | --- | --- |
| `PowerOn`, `PowerOff` | Turns the system on or off | Default |
| `VolumeUp`, `VolumeDown` | Volume, one step; repeats while the key is held | Default |
| `InputTV` | Selects the TV (eARC) input | Default |
| `InputHDMI` | Selects the HDMI input | Default |
| `RearLevelUp`, `RearLevelDown` | Rear speaker level, one step, from -10 to 10; repeats while the key is held | Default |
| `BassUp`, `BassDown` | Bass level, one step, from -10 to 10 with a [subwoofer](#levels-and-settings); repeats while the key is held | Default |
| `VoiceEnhancerOn`, `VoiceEnhancerOff` | Voice enhancer on or off | Default |
| `SoundFieldOn`, `SoundFieldOff` | Sound field on or off | Default |
| `NightModeOn`, `NightModeOff` | Night mode on or off | Default |
| `HdmiCecOn`, `HdmiCecOff` | HDMI-CEC on or off | Optional |
| `AutoStandbyOn`, `AutoStandbyOff` | Auto standby on or off | Optional |

There are no toggles: sending the same On or Off command twice gives the same result.

## Requirements

- Harmony-NG 4.1.0 or later.
- The Sony BRAVIA Theatre system should be on the same network as the Hub, best with a fixed IP address (a DHCP reservation in the router).
- **External control** turned on in Sony's BRAVIA Connect app: **Settings**, **Network settings**.

The plugin needs no Sony account and no cloud service.

## Installation

1. Download the archive for your Hub's platform from the
   [v0.2.0 release](https://github.com/pimw1/sony-bravia-theatre/releases/tag/v0.2.0), or [build it](#build-and-test):

   | Hub platform | Archive |
   | --- | --- |
   | `v4` | `sony-bravia-theatre-plugin.tar.gz` |
   | `v4-time64` | `sony-bravia-theatre-plugin-v4-time64.tar.gz` |

   The Hub refuses an archive for the other platform.
2. In the plugin settings of Harmony-NG, choose **Upload an archive** and select the file.

## Set up the device

1. Add a device of the type **Sony BRAVIA Theatre** and enter its IP address or host name. Leave the port at 33336.
2. In the device's settings, set **Where its state comes from** to **Its plugin reports it**. Without this, Harmony-NG
   does not show the real power, volume and input.
3. Under **Inputs**, add both inputs, with names of your choice: one with the command `InputTV`, one with `InputHDMI`.
4. For power, choose **Automatic**, leave **Keep powered on** off, and set the warm-up time to 1500 ms.

## How it behaves

The details below were measured on the Quad (HT-A9M2).

### Power, volume and input

- **Success means checked.** The system also acknowledges commands that it ignores, so a command succeeds only when a
  fresh read shows its result.
- **One at a time.** Commands are carried out in order. An input sent after `PowerOn` waits until the system has
  started, and then 1 second more, because the system often selects TV by itself during a start.
- **Retries.** `PowerOn` keeps trying for 15 seconds, `PowerOff` for 10 seconds and an input for 4.5 seconds, also over a
  new connection. The Hub waits 5 seconds for a reply; the reported state still shows a later result.
- **Standby.** Only `PowerOn` turns the system on. In standby, all commands but `PowerOn` and `PowerOff` fail with
  `device is in standby`.
- **Replaced commands.** A later input replaces a different one that is still waiting. `PowerOff` cancels waiting inputs,
  volume steps and settings.
- **Live state.** Power, volume and input are reported to Harmony-NG, also when they are changed with Sony's remote or
  app. The input is empty in standby, during a start, and for other sources such as Spotify, Bluetooth and AirPlay.

### Levels and settings

- **Steps only.** The rear and bass levels go up or down by one from their current value, which is read first. If it
  cannot be read, or keeps changing, nothing is sent and the step fails. At the end of the range, -10 or 10, a further
  step does nothing and succeeds.
- **Never sent twice.** If the connection is lost during a step, the plugin only checks the level afterwards. A step that
  failed may therefore have been made: check before you send it again.
- **Lower priority.** Power, volume and input go first; a setting waits until none of them is left.
- **Read when needed.** Settings are read once after a start, and again when the system reports a change or a command
  changed them. They are not polled.
- **Subwoofer.** Without one, the bass level has only the values 0, 1 and 2, and a step outside them is expected to fail.
- **HDMI-CEC.** Turning it off may stop the TV from controlling the volume and power of the system.
- **Auto standby.** Sony's BRAVIA Connect app can keep showing the old setting after a change. Close the app fully and
  open it again to see the current one.

## Limitations and security

- State is sent to the Hub at most once every 1.1 seconds. After a long network outage it can take about a minute to
  connect again.
- At most 4 systems per Hub, and 8 waiting commands per system.
- The control port has no authentication or encryption: with External control on, any device on the network can control
  the system. Never open port 33336 to the internet.

## Build and test

The build needs a big-endian MIPS32 uClibc toolchain from [Bootlin](https://toolchains.bootlin.com/): release 2017.05 for
`v4`, or 2026.08-1 for `v4-time64`. Set `CROSS` to the path and prefix of its tools:

```sh
CROSS=/path/to/toolchain/bin/mips-buildroot-linux-uclibc-
```

Build and package for `v4`:

```sh
mkdir -p build/v4/bin dist
${CROSS}gcc -Wall -Os -s -ffunction-sections -fdata-sections -Wl,--gc-sections -Icommon \
    sony_bravia_theatre.c -o build/v4/bin/sony_bravia_theatre
${CROSS}strip build/v4/bin/sony_bravia_theatre
cp manifest.json build/v4/
tar --sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner --mode=u+rwX,go+rX,go-w \
    -cf - -C build/v4 manifest.json bin/ | gzip -n -9 > dist/sony-bravia-theatre-plugin.tar.gz
```

For `v4-time64`, use the other toolchain. The manifest in the archive must also name the platform:

```sh
mkdir -p build/v4-time64/bin dist
${CROSS}gcc -Wall -Os -s -ffunction-sections -fdata-sections -Wl,--gc-sections -Icommon \
    sony_bravia_theatre.c -o build/v4-time64/bin/sony_bravia_theatre
${CROSS}strip build/v4-time64/bin/sony_bravia_theatre
python3 -c 'import json; m = json.load(open("manifest.json")); m["platform"] = "v4-time64"; print(json.dumps(m, indent=2))' \
    > build/v4-time64/manifest.json
tar --sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner --mode=u+rwX,go+rX,go-w \
    -cf - -C build/v4-time64 manifest.json bin/ | gzip -n -9 > dist/sony-bravia-theatre-plugin-v4-time64.tar.gz
```

The tests run on a Linux computer against a simulated Quad. They need no Hub and no Sony device:

```sh
mkdir -p build
gcc -Wall -Werror -Icommon sony_bravia_theatre.c -o build/sony-bravia-theatre
python3 test_fake_quad.py build/sony-bravia-theatre build/test
```

Power, volume steps, both inputs and all levels and settings in the table above were also tested on a real Quad with
Harmony-NG 4.1.0, with earlier builds of this plugin.

## Acknowledgements

Many thanks to [steamEngineer](https://github.com/steamEngineer), the author of
[bravia-quad-homeassistant](https://github.com/steamEngineer/bravia-quad-homeassistant). That project was an important
reference for the control protocol of the Sony BRAVIA Theatre Quad and for the implementation of this plugin. No code was
copied from it.

The JSON reader comes from [`onkyo-eiscp`](https://github.com/Harmony-NG/harmony-ng-plugins/tree/main/onkyo-eiscp) by
rylos. `common/plugin.h`, `common/events.h` and `fake_ws.py` are unchanged copies from
[harmony-ng-plugins](https://github.com/Harmony-NG/harmony-ng-plugins) by Harmony-NG Community.

## Licence

MIT, see [LICENSE](LICENSE). Plugin copyright (c) 2026 pimw1; the parts from harmony-ng-plugins are under the copyright in
that file.
