To enable or disable mode just open Settings and type command.

| Command       | Description                                                                  |
|:-------------:|------------------------------------------------------------------------------|
| `workmode`    | Adds a switch that hides all muted chats                                     |
| `videoplayer` | Use internal or external video player                                        |
| `endpoints`   | Load custom DC Endpoints file (`*.tdesktop-endpoints`)                       |
| `loadlang`    | Load custom language file (`*.strings`)                                      |
| `loadcolors`  | Load custom palette file (`*.tdesktop-palette`)                              |
| `edittheme`   | Show theme editor sidebar                                                    |
| `debugmode`   | Enable/disable debug logs. All network events will be logged if mode enabled |
| `viewlogs`    | Open the folder where debug logs are saved to                                |
| `testmode`    | You will be switched to test cloud<sup>1</sup>                               |
| `crashplease` | Causes a crash                                                               |
| `moderate`    | Toggle the moderate mode (?)                                                 |
| `getdifference` | Force fetching updates                                                     |
| `endpoints`   | Select an endpoints file (?)                                                 |
| `registertg`  | Force custom scheme register (assign tg:// URIs to `tdesktop`)               |
| `export`      | Export your data                                                             |
| `sounds_reset`| Reset sounds                                                                 |
| `msg_incoming`| Change the sound when a new message comes                                    |
| `call_*`      | Change the sound for calls<sup>2</sup>                                       |

These can be found in [`Telegram/SourceFiles/settings/settings_codes.cpp`](https://github.com/telegramdesktop/tdesktop/blob/dev/Telegram/SourceFiles/settings/settings_codes.cpp).

Notes:
1. While you are connected to the test servers, you can either use your own phone number or use public phone numbers. These are more limited. Test phone numbers are of the form `99966XYYYY`, where `X` is the `dc_id` to connect to (between 1 and 5), and `Y` are random numbers. The code will be `XXXXX` (the `dc_id` you chose repeated 5 times).
2. Possible are `call_incoming`, `call_outgoing`, `call_busy`, `call_connect` and `call_end`.