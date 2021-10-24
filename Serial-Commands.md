The IR Relay can be remote controlled via simple Serial Commands.
Commands are single characters (no newline or carriage returns) to be sent with 115200 baud (8N1).
Each command eventually returns an Ascii response as defined in the table below.
 
| Char  | Description | Returns String | Note | implemented in Version |
| :---: | ----------- | ------- | ---- | ---------------------- |
| `n` | Turn Relaying Explicitly **ON** Now | `okay` | | 1.0.0 |
| `f` | Turn Relaying Explicitly **Off** Now | `okay` |  | 1.0.0 |
| `s` | Check Status | Either of `ready`<br/>`busy`<br/>`virgin` | `ready` refers to the normal Idle state.<br/>`busy` means that we are currently waiting for an IR Code to be learned.<br/>`virgin` is returned if the minimum codes are not stored yet in EEPROM yet (bootstrapping) | 1.0.0 |
| `v` | Check Firmware Version | `x.y.z` | Returns the currently running firmware version as string in the `x.y.z` format | 1.0.0 |
| `l` | Start Learning Essential Codes | Returns line for line<br/>`toggle_learned`<br/>`voldown_learned`<br/>`volup_learned`<br/>`learning_complete`<br/>or `timeout` | `timeout` is only sent after no (further) IR code has been received for 10 seconds, even though the basic learning wasn't completed yet. | 1.0.0 |
| `L` | Start Learning Codes for Explicit Relay Control | Returns multiple lines like<br/>`n_on_learned` or `n_off_learned` | These are **_optional_** convenience codes, allowing the IR-Relay to 'hijack' IR commands sent to a Pre-Amp or DAC, so that selection of certain input channels (e.g. *Phono*) enables the IR-Relay, while others (e.g. *Roon*) disables it.<br/>Training such codes is optional and not required for the relay to work.<br/><br/>`n` enumerates the number of codes learned for each of the two commands, starting at 1.  | 1.0.0 |
| `x` | Exit Code Learning | `learning_exited` or `not_in_learn_mode` |  | 1.0.0 |
| `1` | Learn one IR-Code A | `success` or `timeout` |  | 1.0.0 |
| `2` | Learn one IR-Code B | `success` or `timeout` |  | 1.0.0 |
| `3` | Learn one IR-Code C | `success` or `timeout` |  | 1.0.0 |
| `4` | Learn one IR-Code D | `success` or `timeout` |  | 1.0.0 |
| `5` | Learn one IR-Code E | `success` or `timeout` |  | 1.0.0 |
| `A` | Send IR-Code A | `done` |  | 1.0.0 |
| `B` | Send IR-Code B | `done` |  | 1.0.0 |
| `C` | Send IR-Code C | `done` |  | 1.0.0 |
| `D` | Send IR-Code D | `done` |  | 1.0.0 |
| `E` | Send IR-Code E | `done` |  | 1.0.0 |

