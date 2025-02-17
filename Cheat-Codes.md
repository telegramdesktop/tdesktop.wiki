You can get access to hidden functionality by entering a cheat code blindly in settings (like in a game).

| Code          | Description                                                                                          |
|:----------------:|------------------------------------------------------------------------------------------------------|
| `debugmode`      | Enable/disable debug logs. All network events will be logged if the mode is enabled                  |
| `viewlogs`       | Open the folder where non-debug log is saved to                                                      |
| `testupdate`     | Get a test update (i.e. one that is not even tested to apply correctly) one-time                     |
| `loadlang`       | Load custom language file (`*.strings`)                                                              |
| `crashplease`    | Cause a crash (useful for testing crash reporter)                                                    |
| `moderate`       | Bind keys 1-9 to buttons on bot keyboard. Key `q` sends command `/translate`                         |
| `getdifference`  | Issue `getDifference` MTProto command to fetch chat updates (e.g. messages)                          |
| `loadcolors`     | Load custom palette file (`*.tdesktop-palette`)                                                      |
| `endpoints`      | Load custom DC Endpoints file (`*.tdesktop-endpoints`)                                               |
| `testmode`       | You will be switched to test cloud<sup>1</sup> (works only before any account is added, `Shift+Alt+Right Click` on `Add Account` button after that)|
| `folders`        | Open folders settings                                                                                |
| `registertg`     | Force custom scheme register (assign tg:// and tonsite:// URIs to the app)                           |
| `numberbuttons`  | Bind keys 1-9 to buttons on bot keyboard according to fast_button_mode_ids.json                      |
| `msg_incoming`   | Change the sound when a new message arrives                                                          |
| `call_incoming`  | Change the sound of incoming call                                                                    |
| `call_outgoing`  | Change the sound of outgoing call                                                                    |
| `call_busy`      | Change the sound of busy call                                                                        |
| `call_connect`   | Change the sound of connection call                                                                  |
| `call_end`       | Change the sound of end call                                                                         |
| `sounds_reset`   | Reset sounds                                                                                         |
| `unpacklog`      | Decompress crash log                                                                                 |
| `testchatcolors` | Test chat theme colors                                                                               |
| `customicon`     | Set custom application icon on macOS                                                                 |

These can be found in [`Telegram/SourceFiles/settings/settings_codes.cpp`](https://github.com/telegramdesktop/tdesktop/blob/dev/Telegram/SourceFiles/settings/settings_codes.cpp).

Notes:
1. While you are connected to the test servers, you can either use your own phone number or use public phone numbers. These are more limited. Test phone numbers are of the form `99966XYYYY`, where `X` is the `dc_id` to connect to (between 1 and 5), and `Y` are random numbers. The code will be `XXXXX` (the `dc_id` you chose repeated 5 times).