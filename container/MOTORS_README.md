# Mock `motors` for container testing

`motors` is a stand-in for the thingino-motors v2 command line, used to test
the ONVIF PTZ service in the container without a camera. It keeps the pose
and the moving flag in `/tmp/motors_state` (`x,y,z,moving`) and logs every
call to stderr with the `[MOTORS]` prefix.

| Command | What it does |
|---|---|
| `motors position` | prints `x,y,z` |
| `motors busy` | prints `1` while moving, else `0` |
| `motors goto <x\|-> <y\|->` | absolute move; `-` keeps that axis |
| `motors move <dx> <dy>` | relative move |
| `motors continuous <dx> <dy> [--lease ms]` | runs to the end of travel in the direction of each sign |
| `motors stop` | stops |
| `motors home` | goes to 2000,1000 |
| `motors reload` | no-op |

A move sets the moving flag and clears it after 100 ms.

The ONVIF template wires them in `onvif.json.template`:

```json
"get_position": "/bin/motors position",
"is_moving": "/bin/motors busy",
"move_x": "/bin/motors goto %f -",
"move_y": "/bin/motors goto - %f",
"move_both": "/bin/motors goto %f %f",
"move_x_speed": "/bin/motors continuous %f 0 --lease 60000",
"move_stop": "/bin/motors stop",
"goto_home_position": "/bin/motors home",
"jump_to_abs": "/bin/motors goto %f %f",
"jump_to_rel": "/bin/motors move %f %f"
```
