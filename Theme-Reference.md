_This reference wiki is [a community work in progress](https://github.com/telegramdesktop/tdesktop/issues/2809). Your contributions are welcome._

This is a help reference for Telegram Desktop themes. You can find new themes in the [Desktop Themes Channel](https://t.me/themes). You can also share and exchange themes with your friends by simply sending and receiving them as regular files in the Telegram client.

# Applying a Theme

To apply a theme, download the theme in the _Telegram Desktop_ client and click on it within the client window. In the _Theme Preview_ window, click the **Apply This Theme** button and then the **Keep Changes** button.

If you downloaded the theme from an external source, upload the theme in the _Telegram Desktop_ client (any chat; perhaps in your own chat), download it again in the client, and click on it within the client window.

You can also apply a theme by visiting _Settings_ and clicking on **Choose from file** in the _Chat background_ section. Open the `.tdesktop-theme` file here to load the theme. **Tip:** If you load a theme this way, it is reloaded each time you launch the app. This maybe helpful if you're making changes to the theme.

# Creating a New Theme

To create a theme with just a color scheme, you only need a single text file with the extension `.tdesktop-theme` (instead of `.txt`). The text is a list of color constants and their defined colors.

To create a theme with a background image included you should put two files in a ZIP archive:

1. The color scheme in a text file. This file should be named `colors.tdesktop-theme`.
1. The background image in JPEG or PNG format. It can be named `background.jpg`, `background.png`, `tiled.jpg` or `tiled.png`. You should name it `background` if you'd like it not to be tiled, or `tiled` if you'd like it to be tiled.

After that you need to change the extension of your ZIP archive from `.zip` to `.tdesktop-theme`, so you'll have:

    mytheme.tdesktop-theme (a ZIP archive)
    |-colors.tdesktop-theme (a text file)
    '-background.jpg (or tiled.jpg, background.png, tiled.png)

# Color Constants

The standard list of color constants (shown below) define colors for user interface components of Telegram Desktop. The default colors are defined in the [default theme color file](https://github.com/telegramdesktop/tdesktop/blob/master/Telegram/Resources/default.tdesktop-theme).

The color of a constant is defined in hexadecimal format with RGB or RGBA notation. The A in RGBA stands for alpha, which defines the amount of transparency.

    activeButtonBgOver: #00a32b; //RGB
    msgStickerOverlay: #2223237f; //RGBA

A constant can reuse the color defined for another constant:

    windowActiveTextFg: #15cd7d;
    msgInServiceFg: windowActiveTextFg;

Beyond the standard list, custom constants can also be defined for easy reference and reuse:

    COLOR_GREEN_LIGHT: #15cd7d;
    windowBoldFgOver: COLOR_GREEN_LIGHT;
    menuIconFgOver: COLOR_GREEN_LIGHT;

## Standard Color Constants

<table border="0" cellspacing="0" cellpadding="6" rules="groups" frame="voide">
  <thead>
    <tr>
      <th scope="col" class="left">Constant</th>
      <th scope="col" class="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22335151/7a9e765e-e418-11e6-8d55-ffc409bf0901.png">activeButtonBg</a></td>
      <td class="left">Default active button background</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22335152/7ac3d0b6-e418-11e6-9287-25ea428acee6.png">activeButtonBgOver</a></td>
      <td class="left">Default active button background with mouse over</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22335153/7af74770-e418-11e6-8eda-cfb3f1a9eda6.png">activeButtonBgRipple</a></td>
      <td class="left">Default active button ripple effect</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22336569/a63109a8-e41d-11e6-9463-12da99518ab7.png">activeButtonFg</a></td>
      <td class="left">Default active button text</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22336570/a637a128-e41d-11e6-824b-f9b96fd5db1a.png">activeButtonFgOver</a></td>
      <td class="left">Default active button text with mouse over</td>
    </tr>
    <tr>
      <td class="left">activeButtonSecondaryFg</td>
      <td class="left">Default active button additional text (selected messages counter in forward / delete buttons)</td>
    </tr>
    <tr>
      <td class="left">activeButtonSecondaryFgOver</td>
      <td class="left">Default active button additional text with mouse over</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22336571/a63d6194-e41d-11e6-8b74-47bebb18ef0c.png">activeLineFg</a></td>
      <td class="left">Default active line (like code input field bottom border when you log in and field is focused)</td>
    </tr>
    <tr>
      <td class="left">activeLineFgError</td>
      <td class="left">Default active line for error state (like code input field bottom border when you log in and you've entered incorrect code)</td>
    </tr>
    <tr>
      <td class="left">attentionButtonBgOver</td>
      <td class="left">Default attention button background with mouse over</td>
    </tr>
    <tr>
      <td class="left">attentionButtonBgRipple</td>
      <td class="left">Default attention button ripple effect</td>
    </tr>
    <tr>
      <td class="left">attentionButtonFg</td>
      <td class="left">Default attention button text (like confirm button on log out)</td>
    </tr>
    <tr>
      <td class="left">attentionButtonFgOver</td>
      <td class="left">Default attention button text with mouse over</td>
    </tr>
    <tr>
      <td class="left">boxBg</td>
      <td class="left">Box background</td>
    </tr>
    <tr>
      <td class="left">boxSearchBg</td>
      <td class="left">Box search field background (like in contacts box)</td>
    </tr>
    <tr>
      <td class="left">boxSearchCancelIconFg</td>
      <td class="left">Search cancel X button icon (like in contacts box) (not implemented yet)</td>
    </tr>
    <tr>
      <td class="left">boxSearchCancelIconFgOver</td>
      <td class="left">Search cancel X button icon with mouse over (not implemented yet)</td>
    </tr>
    <tr>
      <td class="left">boxTextFg</td>
      <td class="left">Box text</td>
    </tr>
    <tr>
      <td class="left">boxTextFgError</td>
      <td class="left">Rejecting box text (like when choosing username that is occupied)</td>
    </tr>
    <tr>
      <td class="left">boxTextFgGood</td>
      <td class="left">Accepted box text (like when choosing username that is not occupied)</td>
    </tr>
    <tr>
      <td class="left">boxTitleAdditionalFg</td>
      <td class="left">Box title additional text (like in create group box when you see chosen members count)</td>
    </tr>
    <tr>
      <td class="left">boxTitleCloseFg</td>
      <td class="left">Settings close icon and box search cancel icon (like in contacts box)</td>
    </tr>
    <tr>
      <td class="left">boxTitleCloseFgOver</td>
      <td class="left">Settings close icon and box search cancel icon (like in contacts box) with mouse over</td>
    </tr>
    <tr>
      <td class="left">boxTitleFg</td>
      <td class="left">Box title text</td>
    </tr>
    <tr>
      <td class="left">cancelIconFg</td>
      <td class="left">Default for settings close icon and box search cancel icon</td>
    </tr>
    <tr>
      <td class="left">cancelIconFgOver</td>
      <td class="left">Default for settings close icon and box search cancel icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">checkboxFg</td>
      <td class="left">Default unchecked checkbox rounded rectangle (and also emoji category icons)</td>
    </tr>
    <tr>
      <td class="left">contactsBg</td>
      <td class="left">Contacts (and some other) box row background</td>
    </tr>
    <tr>
      <td class="left">contactsBgOver</td>
      <td class="left">Contacts (and some other) box row background with mouse over</td>
    </tr>
    <tr>
      <td class="left">contactsNameFg</td>
      <td class="left">Contacts (and some other) box row name text</td>
    </tr>
    <tr>
      <td class="left">contactsStatusFg</td>
      <td class="left">Contacts (and some other) box row additional text (like last seen stamp)</td>
    </tr>
    <tr>
      <td class="left">contactsStatusFgOnline</td>
      <td class="left">Contacts (and some other) box row active additional text (like online status)</td>
    </tr>
    <tr>
      <td class="left">contactsStatusFgOver</td>
      <td class="left">Contacts (and some other) box row additional text (like last seen stamp) with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsBg</td>
      <td class="left">Chat list background</td>
    </tr>
    <tr>
      <td class="left">dialogsBgActive</td>
      <td class="left">Chat list background for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsBgOver</td>
      <td class="left">Chat list background with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsChatIconFg</td>
      <td class="left">Chat list group or channel icon</td>
    </tr>
    <tr>
      <td class="left">dialogsChatIconFgActive</td>
      <td class="left">Chat list group or channel icon for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsChatIconFgOver</td>
      <td class="left">Chat list group or channel icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsDateFg</td>
      <td class="left">Chat list date text</td>
    </tr>
    <tr>
      <td class="left">dialogsDateFgActive</td>
      <td class="left">Chat list date text for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsDateFgOver</td>
      <td class="left">Chat list date text with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsDraftFg</td>
      <td class="left">Chat list draft label</td>
    </tr>
    <tr>
      <td class="left">dialogsDraftFgActive</td>
      <td class="left">Chat list draft label for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsDraftFgOver</td>
      <td class="left">Chat list draft label with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsForwardBg</td>
      <td class="left">Forwarding panel background (when forwarding messages in the smallest window size)</td>
    </tr>
    <tr>
      <td class="left">dialogsForwardFg</td>
      <td class="left">Forwarding panel text (when forwarding messages in the smallest window size)</td>
    </tr>
    <tr>
      <td class="left">dialogsMenuIconFg</td>
      <td class="left">Main menu and lock telegram icon</td>
    </tr>
    <tr>
      <td class="left">dialogsMenuIconFgOver</td>
      <td class="left">Main menu and lock telegram icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsNameFg</td>
      <td class="left">Chat list name text</td>
    </tr>
    <tr>
      <td class="left">dialogsNameFgActive</td>
      <td class="left">Chat list name text for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsNameFgOver</td>
      <td class="left">Chat list name text with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsSendingIconFg</td>
      <td class="left">Chat list sending message icon (clock)</td>
    </tr>
    <tr>
      <td class="left">dialogsSendingIconFgActive</td>
      <td class="left">Chat list sending message icon (clock) for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsSendingIconFgOver</td>
      <td class="left">Chat list sending message icon (clock) with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsSentIconFg</td>
      <td class="left">Chat list sent message tick / double tick icon</td>
    </tr>
    <tr>
      <td class="left">dialogsSentIconFgActive</td>
      <td class="left">Chat list sent message tick / double tick icon for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsSentIconFgOver</td>
      <td class="left">Chat list sent message tick / double tick icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsTextFg</td>
      <td class="left">Chat list message text</td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgActive</td>
      <td class="left">Chat list message text for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgOver</td>
      <td class="left">Chat list message text with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgService</td>
      <td class="left">Chat list group sender name text (or media message type text)</td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgServiceActive</td>
      <td class="left">Chat list group sender name text for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgServiceOver</td>
      <td class="left">Chat list group sender name text with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBg</td>
      <td class="left">Chat list unread badge background for not muted chat</td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgActive</td>
      <td class="left">Chat list unread badge background for not muted chat for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgMuted</td>
      <td class="left">Chat list unread badge background for muted chat</td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgMutedActive</td>
      <td class="left">Chat list unread badge background for muted chat for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgMutedOver</td>
      <td class="left">Chat list unread badge background for muted chat with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgOver</td>
      <td class="left">Chat list unread badge background for not muted chat with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadFg</td>
      <td class="left">Chat list unread badge text</td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadFgActive</td>
      <td class="left">Chat list unread badge text for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadFgOver</td>
      <td class="left">Chat list unread badge text with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconBg</td>
      <td class="left">Chat list verified icon background</td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconBgActive</td>
      <td class="left">Chat list verified icon background for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconBgOver</td>
      <td class="left">Chat list verified icon background with mouse over</td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconFg</td>
      <td class="left">Chat list verified icon check</td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconFgActive</td>
      <td class="left">Chat list verified icon check for current (active) chat</td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconFgOver</td>
      <td class="left">Chat list verified icon check with mouse over</td>
    </tr>
    <tr>
      <td class="left">emojiPanBg</td>
      <td class="left">Emoji panel background</td>
    </tr>
    <tr>
      <td class="left">emojiPanCategories</td>
      <td class="left">Emoji panel categories background</td>
    </tr>
    <tr>
      <td class="left">emojiPanHeaderBg</td>
      <td class="left">Emoji panel section header background</td>
    </tr>
    <tr>
      <td class="left">emojiPanHeaderFg</td>
      <td class="left">Emoji panel section header text</td>
    </tr>
    <tr>
      <td class="left">filterInputBorderFg</td>
      <td class="left">Default rounded input field border (like in chats list search field when field is focused)</td>
    </tr>
    <tr>
      <td class="left">filterInputInactiveBg</td>
      <td class="left">Default rounded input field background (like in chats list search field when field is inactive)</td>
    </tr>
    <tr>
      <td class="left">historyCaptionInFg</td>
      <td class="left">Inbox media caption text</td>
    </tr>
    <tr>
      <td class="left">historyCaptionOutFg</td>
      <td class="left">Outbox media caption text</td>
    </tr>
    <tr>
      <td class="left">historyComposeAreaBg</td>
      <td class="left">History compose area background (message write area / reply information / forwarding information)</td>
    </tr>
    <tr>
      <td class="left">historyComposeAreaFg</td>
      <td class="left">History compose area text</td>
    </tr>
    <tr>
      <td class="left">historyComposeAreaFgService</td>
      <td class="left">History compose area text when replying to a media message</td>
    </tr>
    <tr>
      <td class="left">historyComposeButtonBg</td>
      <td class="left">Unblock / join channel / mute channel button background</td>
    </tr>
    <tr>
      <td class="left">historyComposeButtonBgOver</td>
      <td class="left">Unblock / join channel / mute channel button background with mouse over</td>
    </tr>
    <tr>
      <td class="left">historyComposeButtonBgRipple</td>
      <td class="left">Unblock / join channel / mute channel button ripple effect</td>
    </tr>
    <tr>
      <td class="left">historyComposeIconFg</td>
      <td class="left">History compose area icon (like emoji, attach, bot command..)</td>
    </tr>
    <tr>
      <td class="left">historyComposeIconFgOver</td>
      <td class="left">History compose area icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">historyFileInIconFg</td>
      <td class="left">Inbox file without thumbnail (like audio file) download arrow icon</td>
    </tr>
    <tr>
      <td class="left">historyFileInIconFgSelected</td>
      <td class="left">Inbox selected file without thumbnail (like audio file) download arrow icon</td>
    </tr>
    <tr>
      <td class="left">historyFileInRadialFg</td>
      <td class="left">Inbox file without thumbnail (like audio file) radial download animation line</td>
    </tr>
    <tr>
      <td class="left">historyFileInRadialFgSelected</td>
      <td class="left">Inbox selected file without thumbnail (like audio file) radial download animation line</td>
    </tr>
    <tr>
      <td class="left">historyFileNameInFg</td>
      <td class="left">Inbox media filename text</td>
    </tr>
    <tr>
      <td class="left">historyFileNameOutFg</td>
      <td class="left">Outbox media filename text</td>
    </tr>
    <tr>
      <td class="left">historyFileOutIconFg</td>
      <td class="left">Outbox file without thumbnail (like audio file) download arrow icon</td>
    </tr>
    <tr>
      <td class="left">historyFileOutIconFgSelected</td>
      <td class="left">Outbox selected file without thumbnail (like audio file) download arrow icon</td>
    </tr>
    <tr>
      <td class="left">historyFileOutRadialFg</td>
      <td class="left">Outbox file without thumbnail (like audio file) radial download animation line</td>
    </tr>
    <tr>
      <td class="left">historyFileOutRadialFgSelected</td>
      <td class="left">Outbox selected file without thumbnail (like audio file) radial download animation line</td>
    </tr>
    <tr>
      <td class="left">historyFileThumbIconFg</td>
      <td class="left">File with thumbnail (or photo / video) download arrow icon</td>
    </tr>
    <tr>
      <td class="left">historyFileThumbIconFgSelected</td>
      <td class="left">Selected file with thumbnail (or photo / video) download arrow icon</td>
    </tr>
    <tr>
      <td class="left">historyFileThumbRadialFg</td>
      <td class="left">File with thumbnail (or photo / video) radial download animation line</td>
    </tr>
    <tr>
      <td class="left">historyFileThumbRadialFgSelected</td>
      <td class="left">Selected file with thumbnail (or photo / video) radial download animation line</td>
    </tr>
    <tr>
      <td class="left">historyForwardChooseBg</td>
      <td class="left">Forwarding messages in a large window size "choose recipient" background</td>
    </tr>
    <tr>
      <td class="left">historyForwardChooseFg</td>
      <td class="left">Forwarding messages in a large window size "choose recipient" text</td>
    </tr>
    <tr>
      <td class="left">historyIconFgInverted</td>
      <td class="left">Media message tick / double tick icon (like in sent photo)</td>
    </tr>
    <tr>
      <td class="left">historyOutIconFg</td>
      <td class="left">Outbox message tick / double tick icon</td>
    </tr>
    <tr>
      <td class="left">historyOutIconFgSelected</td>
      <td class="left">Outbox message tick / double tick icon in a selected message</td>
    </tr>
    <tr>
      <td class="left">historyPeer1NameFg</td>
      <td class="left">Red group member name</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57178574-9170d800-6ead-11e9-8c36-416e3f2140eb.png">historyPeer1UserpicBg</a></td>
      <td class="left">Red userpic background</td>
    </tr>
    <tr>
      <td class="left">historyPeer2NameFg</td>
      <td class="left">Green group member name</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57178574-9170d800-6ead-11e9-8c36-416e3f2140eb.png">historyPeer2UserpicBg</a></td>
      <td class="left">Green userpic background</td>
    </tr>
    <tr>
      <td class="left">historyPeer3NameFg</td>
      <td class="left">Yellow group member name</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57178574-9170d800-6ead-11e9-8c36-416e3f2140eb.png">historyPeer3UserpicBg</a></td>
      <td class="left">Yellow userpic background</td>
    </tr>
    <tr>
      <td class="left">historyPeer4NameFg</td>
      <td class="left">Blue group member name</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57178574-9170d800-6ead-11e9-8c36-416e3f2140eb.png">historyPeer4UserpicBg</a></td>
      <td class="left">Blue userpic background</td>
    </tr>
    <tr>
      <td class="left">historyPeer5NameFg</td>
      <td class="left">Purple group member name</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57178574-9170d800-6ead-11e9-8c36-416e3f2140eb.png">historyPeer5UserpicBg</a></td>
      <td class="left">Purple userpic background</td>
    </tr>
    <tr>
      <td class="left">historyPeer6NameFg</td>
      <td class="left">Pink group member name</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57178574-9170d800-6ead-11e9-8c36-416e3f2140eb.png">historyPeer6UserpicBg</a></td>
      <td class="left">Pink userpic background</td>
    </tr>
    <tr>
      <td class="left">historyPeer7NameFg</td>
      <td class="left">Sea group member name</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57178574-9170d800-6ead-11e9-8c36-416e3f2140eb.png">historyPeer7UserpicBg</a></td>
      <td class="left">Sea userpic background</td>
    </tr>
    <tr>
      <td class="left">historyPeer8NameFg</td>
      <td class="left">Orange group member name</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57178574-9170d800-6ead-11e9-8c36-416e3f2140eb.png">historyPeer8UserpicBg</a></td>
      <td class="left">Orange userpic background</td>
    </tr>
    <tr>
      <td class="left">historyPeerUserpicFg</td>
      <td class="left">Default userpic initials</td>
    </tr>
    <tr>
      <td class="left">historyPinnedBg</td>
      <td class="left">Pinned message area background</td>
    </tr>
    <tr>
      <td class="left">historyReplyBg</td>
      <td class="left">Reply / forward / edit message area background</td>
    </tr>
    <tr>
      <td class="left">historyReplyCancelFg</td>
      <td class="left">Reply / forward / edit message cancel button</td>
    </tr>
    <tr>
      <td class="left">historyReplyCancelFgOver</td>
      <td class="left">Reply / forward / edit message cancel button with mouse over</td>
    </tr>
    <tr>
      <td class="left">historyReplyIconFg</td>
      <td class="left">Reply / forward / edit message left icon</td>
    </tr>
    <tr>
      <td class="left">historyScrollBarBg</td>
      <td class="left">Scroll bar current rectangle, the bar itself in the chat view (adjusted)</td>
    </tr>
    <tr>
      <td class="left">historyScrollBarBgOver</td>
      <td class="left">Scroll bar current rectangle with mouse over it in the chat view (adjusted)</td>
    </tr>
    <tr>
      <td class="left">historyScrollBg</td>
      <td class="left">Scroll bar background (adjusted)</td>
    </tr>
    <tr>
      <td class="left">historyScrollBgOver</td>
      <td class="left">Scroll bar background with mouse over the scroll bar (adjusted)</td>
    </tr>
    <tr>
      <td class="left">historySendIconFg</td>
      <td class="left">Send message icon</td>
    </tr>
    <tr>
      <td class="left">historySendIconFgOver</td>
      <td class="left">Send message icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">historySendingInIconFg</td>
      <td class="left">Inbox sending message icon (clock) (like in sent messages to yourself or in sent messages to a channel)</td>
    </tr>
    <tr>
      <td class="left">historySendingInvertedIconFg</td>
      <td class="left">Media sending message icon (clock) (like in sent photo)</td>
    </tr>
    <tr>
      <td class="left">historySendingOutIconFg</td>
      <td class="left">Outbox sending message icon (clock)</td>
    </tr>
    <tr>
      <td class="left">historyTextInFg</td>
      <td class="left">Inbox message text</td>
    </tr>
    <tr>
      <td class="left">historyTextOutFg</td>
      <td class="left">Outbox message text</td>
    </tr>
    <tr>
      <td class="left">historyToDownBg</td>
      <td class="left">Arrow button background (to scroll to the end of the viewed chat)</td>
    </tr>
    <tr>
      <td class="left">historyToDownBgOver</td>
      <td class="left">Arrow button background with mouse over</td>
    </tr>
    <tr>
      <td class="left">historyToDownBgRipple</td>
      <td class="left">Arrow button ripple effect</td>
    </tr>
    <tr>
      <td class="left">historyToDownFg</td>
      <td class="left">Arrow button icon</td>
    </tr>
    <tr>
      <td class="left">historyToDownFgOver</td>
      <td class="left">Arrow button icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">historyToDownShadow</td>
      <td class="left">Arrow button shadow</td>
    </tr>
    <tr>
      <td class="left">historyUnreadBarBg</td>
      <td class="left">New unread messages bar background</td>
    </tr>
    <tr>
      <td class="left">historyUnreadBarBorder</td>
      <td class="left">New unread messages bar shadow</td>
    </tr>
    <tr>
      <td class="left">historyUnreadBarFg</td>
      <td class="left">New unread messages bar text</td>
    </tr>
    <tr>
      <td class="left">imageBg</td>
      <td class="left">Image background fallback (when photo size is less than minimum allowed)</td>
    </tr>
    <tr>
      <td class="left">imageBgTransparent</td>
      <td class="left">Image background when displaying an image with opacity where no opacity is needed</td>
    </tr>
    <tr>
      <td class="left">inputBorderFg</td>
      <td class="left">Default input field bottom border (like in code input field when you log in and field is not focused)</td>
    </tr>
    <tr>
      <td class="left">introBg</td>
      <td class="left">Login background</td>
    </tr>
    <tr>
      <td class="left">introCoverBottomBg</td>
      <td class="left">Intro gradient bottom (to)</td>
    </tr>
    <tr>
      <td class="left">introCoverIconsFg</td>
      <td class="left">Intro cloud graphics</td>
    </tr>
    <tr>
      <td class="left">introCoverPlaneInner</td>
      <td class="left">Intro plane part</td>
    </tr>
    <tr>
      <td class="left">introCoverPlaneOuter</td>
      <td class="left">Intro plane part</td>
    </tr>
    <tr>
      <td class="left">introCoverPlaneTop</td>
      <td class="left">Intro plane part</td>
    </tr>
    <tr>
      <td class="left">introCoverPlaneTrace</td>
      <td class="left">Intro plane traces</td>
    </tr>
    <tr>
      <td class="left">introCoverTopBg</td>
      <td class="left">Intro gradient top (from)</td>
    </tr>
    <tr>
      <td class="left">introDescriptionFg</td>
      <td class="left">Login description text</td>
    </tr>
    <tr>
      <td class="left">introErrorFg</td>
      <td class="left">Login error text (like when providing a wrong log in code)</td>
    </tr>
    <tr>
      <td class="left">introTitleFg</td>
      <td class="left">Login title text</td>
    </tr>
    <tr>
      <td class="left">layerBg</td>
      <td class="left">Box and main menu background layer fade</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57172451-33b3a000-6e5b-11e9-8a59-9506c8a32f0a.png">lightButtonBg</a></td>
      <td class="left">Default light button background (like buttons in boxes)</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57172452-33b3a000-6e5b-11e9-98b7-71f3ca13bbdb.png">lightButtonBgOver</a></td>
      <td class="left">Default light button background with mouse over</td>
    </tr>
    <tr>
      <td class="left">lightButtonBgRipple</td>
      <td class="left">Default light button ripple effect</td>
    </tr>
    <tr>
      <td class="left">lightButtonFg</td>
      <td class="left">Default light button text</td>
    </tr>
    <tr>
      <td class="left">lightButtonFgOver</td>
      <td class="left">Default light button text with mouse over</td>
    </tr>
    <tr>
      <td class="left">mainMenuBg</td>
      <td class="left">Main menu background</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57173105-24395480-6e65-11e9-97f6-98263b23de7b.png">mainMenuCoverBg</a></td>
      <td class="left">Main menu top cover background</td>
    </tr>
    <tr>
      <td class="left"><a href="https://user-images.githubusercontent.com/455901/57173106-24d1eb00-6e65-11e9-9258-63bc174e6327.png">mainMenuCoverFg</a></td>
      <td class="left">Main menu top cover text</td>
    </tr>
    <tr>
      <td class="left">mediaInFg</td>
      <td class="left">Inbox media message status text (like in file that is being downloaded)</td>
    </tr>
    <tr>
      <td class="left">mediaInFgSelected</td>
      <td class="left">Inbox selected media message status text (like in file that is being downloaded)</td>
    </tr>
    <tr>
      <td class="left">mediaOutFg</td>
      <td class="left">Outbox media message status text (like in file that is being downloaded)</td>
    </tr>
    <tr>
      <td class="left">mediaOutFgSelected</td>
      <td class="left">Outbox selected media message status text (like in file that is being downloaded)</td>
    </tr>
    <tr>
      <td class="left">mediaPlayerActiveFg</td>
      <td class="left">Audio file player playback progress already played part</td>
    </tr>
    <tr>
      <td class="left">mediaPlayerBg</td>
      <td class="left">Audio file player background</td>
    </tr>
    <tr>
      <td class="left">mediaPlayerDisabledFg</td>
      <td class="left">Audio file player loading progress (when you're playing an audio file and switch to the previous one which is not loaded yet)</td>
    </tr>
    <tr>
      <td class="left">mediaPlayerInactiveFg</td>
      <td class="left">Audio file player playback progress upcoming (not played yet) part with mouse over</td>
    </tr>
    <tr>
      <td class="left">mediaviewBg</td>
      <td class="left">Media Viewer background</td>
    </tr>
    <tr>
      <td class="left">mediaviewCaptionBg</td>
      <td class="left">Caption text background (when viewing photo with caption)</td>
    </tr>
    <tr>
      <td class="left">mediaviewCaptionFg</td>
      <td class="left">Caption text</td>
    </tr>
    <tr>
      <td class="left">mediaviewControlBg</td>
      <td class="left">Controls background (like next photo / previous photo)</td>
    </tr>
    <tr>
      <td class="left">mediaviewControlFg</td>
      <td class="left">Controls icon (like next photo / previous photo)</td>
    </tr>
    <tr>
      <td class="left">mediaviewFileBg</td>
      <td class="left">File rectangle background (when you view a png file in Media Viewer and go to a previous, not loaded yet, file)</td>
    </tr>
    <tr>
      <td class="left">mediaviewFileBlueCornerFg</td>
      <td class="left">Blue file thumbnail placeholder corner in file rectangle (for a file without thumbnail, like .dmg)</td>
    </tr>
    <tr>
      <td class="left">mediaviewFileExtFg</td>
      <td class="left">File extension text in file thumbnail placeholder in file rectangle</td>
    </tr>
    <tr>
      <td class="left">mediaviewFileGreenCornerFg</td>
      <td class="left">Green file thumbnail placeholder corner in file rectangle (for a file without thumbnail, like .exe)</td>
    </tr>
    <tr>
      <td class="left">mediaviewFileNameFg</td>
      <td class="left">File name in file rectangle</td>
    </tr>
    <tr>
      <td class="left">mediaviewFileRedCornerFg</td>
      <td class="left">Red file thumbnail placeholder corner in file rectangle (for a file without thumbnail, like .pdf)</td>
    </tr>
    <tr>
      <td class="left">mediaviewFileSizeFg</td>
      <td class="left">File size text in file rectangle</td>
    </tr>
    <tr>
      <td class="left">mediaviewFileYellowCornerFg</td>
      <td class="left">Yellow file thumbnail placeholder corner in file rectangle (for a file without thumbnail, like .zip)</td>
    </tr>
    <tr>
      <td class="left">mediaviewMenuBg</td>
      <td class="left">Context menu in Media Viewer background</td>
    </tr>
    <tr>
      <td class="left">mediaviewMenuBgOver</td>
      <td class="left">Context menu item background with mouse over</td>
    </tr>
    <tr>
      <td class="left">mediaviewMenuBgRipple</td>
      <td class="left">Context menu item ripple effect</td>
    </tr>
    <tr>
      <td class="left">mediaviewMenuFg</td>
      <td class="left">Context menu item text</td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackActive</td>
      <td class="left">Video playback progress already played part</td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackActiveOver</td>
      <td class="left">Video playback progress already played part with mouse over</td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackIconFg</td>
      <td class="left">Video playback controls icon</td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackIconFgOver</td>
      <td class="left">Video playback controls icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackInactive</td>
      <td class="left">Video playback progress upcoming (not played yet) part</td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackInactiveOver</td>
      <td class="left">Video playback progress upcoming (not played yet) part with mouse over</td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackProgressFg</td>
      <td class="left">Video playback progress text</td>
    </tr>
    <tr>
      <td class="left">mediaviewSaveMsgBg</td>
      <td class="left">Save to file toast message background in Media Viewer</td>
    </tr>
    <tr>
      <td class="left">mediaviewSaveMsgFg</td>
      <td class="left">Save to file toast message text</td>
    </tr>
    <tr>
      <td class="left">mediaviewTextLinkFg</td>
      <td class="left">Caption text link</td>
    </tr>
    <tr>
      <td class="left">mediaviewTransparentBg</td>
      <td class="left">Transparent filling part (when viewing a transparent .png file in Media Viewer)</td>
    </tr>
    <tr>
      <td class="left">mediaviewTransparentFg</td>
      <td class="left">Another transparent filling part</td>
    </tr>
    <tr>
      <td class="left">mediaviewVideoBg</td>
      <td class="left">Media Viewer background when viewing a video in full screen</td>
    </tr>
    <tr>
      <td class="left">membersAboutLimitFg</td>
      <td class="left">Text in channel members box about the limit (max 200 last members are shown)</td>
    </tr>
    <tr>
      <td class="left">menuBg</td>
      <td class="left">Default popup menu background</td>
    </tr>
    <tr>
      <td class="left">menuBgOver</td>
      <td class="left">Default popup menu item background with mouse over</td>
    </tr>
    <tr>
      <td class="left">menuBgRipple</td>
      <td class="left">Default popup menu item ripple effect</td>
    </tr>
    <tr>
      <td class="left">menuFgDisabled</td>
      <td class="left">Default popup menu item disabled text (like unavailable items in message field context menu)</td>
    </tr>
    <tr>
      <td class="left">menuIconFg</td>
      <td class="left">Default popup menu item icon (like main menu)</td>
    </tr>
    <tr>
      <td class="left">menuIconFgOver</td>
      <td class="left">Default popup menu item icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">menuSeparatorFg</td>
      <td class="left">Default popup menu separator (like in message field context menu)</td>
    </tr>
    <tr>
      <td class="left">menuSubmenuArrowFg</td>
      <td class="left">Default popup menu submenu arrow icon (like in message field context menu in case of RTL system language)</td>
    </tr>
    <tr>
      <td class="left">msgBotKbIconFg</td>
      <td class="left">Bot inline keyboard button icon in the top-right corner (like in @vote bot when a poll is ready to be shared)</td>
    </tr>
    <tr>
      <td class="left">msgBotKbOverBgAdd</td>
      <td class="left">This is painted over a bot inline keyboard button (which has msgServiceBg background) when mouse is over that button</td>
    </tr>
    <tr>
      <td class="left">msgBotKbRippleBg</td>
      <td class="left">Bot inline keyboard button ripple effect</td>
    </tr>
    <tr>
      <td class="left">msgDateImgBg</td>
      <td class="left">Media message time bubble background (like time bubble in a sent photo) or file with thumbnail download icon circle background</td>
    </tr>
    <tr>
      <td class="left">msgDateImgBgOver</td>
      <td class="left">Media message download icon circle background with mouse over (like file with thumbnail download icon)</td>
    </tr>
    <tr>
      <td class="left">msgDateImgBgSelected</td>
      <td class="left">Selected media message time bubble background</td>
    </tr>
    <tr>
      <td class="left">msgDateImgFg</td>
      <td class="left">Media message time text (like time text in a sent photo)</td>
    </tr>
    <tr>
      <td class="left">msgFile1Bg</td>
      <td class="left">Blue shared links / files without image square thumbnail</td>
    </tr>
    <tr>
      <td class="left">msgFile1BgDark</td>
      <td class="left">Blue shared files without image download circle background</td>
    </tr>
    <tr>
      <td class="left">msgFile1BgOver</td>
      <td class="left">Blue shared files without image download circle background with mouse over</td>
    </tr>
    <tr>
      <td class="left">msgFile1BgSelected</td>
      <td class="left">Blue shared files without image download circle background if file is selected</td>
    </tr>
    <tr>
      <td class="left">msgFile2Bg</td>
      <td class="left">Green shared links / shared files without image square thumbnail</td>
    </tr>
    <tr>
      <td class="left">msgFile2BgDark</td>
      <td class="left">Green shared files without image download circle background</td>
    </tr>
    <tr>
      <td class="left">msgFile2BgOver</td>
      <td class="left">Green shared files without image download circle background with mouse over</td>
    </tr>
    <tr>
      <td class="left">msgFile2BgSelected</td>
      <td class="left">Green shared files without image download circle background if file is selected</td>
    </tr>
    <tr>
      <td class="left">msgFile3Bg</td>
      <td class="left">Red shared links / shared files without image square thumbnail</td>
    </tr>
    <tr>
      <td class="left">msgFile3BgDark</td>
      <td class="left">Red shared files without image download circle background</td>
    </tr>
    <tr>
      <td class="left">msgFile3BgOver</td>
      <td class="left">Red shared files without image download circle background with mouse over</td>
    </tr>
    <tr>
      <td class="left">msgFile3BgSelected</td>
      <td class="left">Red shared files without image download circle background if file is selected</td>
    </tr>
    <tr>
      <td class="left">msgFile4Bg</td>
      <td class="left">Yellow shared links / shared files without image square thumbnail</td>
    </tr>
    <tr>
      <td class="left">msgFile4BgDark</td>
      <td class="left">Yellow shared files without image download circle background</td>
    </tr>
    <tr>
      <td class="left">msgFile4BgOver</td>
      <td class="left">Yellow shared files without image download circle background with mouse over</td>
    </tr>
    <tr>
      <td class="left">msgFile4BgSelected</td>
      <td class="left">Yellow shared files without image download circle background if file is selected</td>
    </tr>
    <tr>
      <td class="left">msgFileInBg</td>
      <td class="left">Inbox audio file download circle background</td>
    </tr>
    <tr>
      <td class="left">msgFileInBgOver</td>
      <td class="left">Inbox audio file download circle background with mouse over</td>
    </tr>
    <tr>
      <td class="left">msgFileInBgSelected</td>
      <td class="left">Inbox selected audio file download circle background</td>
    </tr>
    <tr>
      <td class="left">msgFileOutBg</td>
      <td class="left">Outbox audio file download circle background</td>
    </tr>
    <tr>
      <td class="left">msgFileOutBgOver</td>
      <td class="left">Outbox audio file download circle background with mouse over</td>
    </tr>
    <tr>
      <td class="left">msgFileOutBgSelected</td>
      <td class="left">Outbox selected audio file download circle background</td>
    </tr>
    <tr>
      <td class="left">msgFileThumbLinkInFg</td>
      <td class="left">Inbox media file message with thumbnail download / open with button text</td>
    </tr>
    <tr>
      <td class="left">msgFileThumbLinkInFgSelected</td>
      <td class="left">Inbox selected media file message with thumbnail download / open with button text</td>
    </tr>
    <tr>
      <td class="left">msgFileThumbLinkOutFg</td>
      <td class="left">Outbox media file message with thumbnail download / open with button text</td>
    </tr>
    <tr>
      <td class="left">msgFileThumbLinkOutFgSelected</td>
      <td class="left">Outbox selected media file message with thumbnail download / open with button text</td>
    </tr>
    <tr>
      <td class="left">msgImgReplyBarColor</td>
      <td class="left">Sticker message reply outline</td>
    </tr>
    <tr>
      <td class="left">msgInBg</td>
      <td class="left">Inbox message background</td>
    </tr>
    <tr>
      <td class="left">msgInBgSelected</td>
      <td class="left">Inbox selected message background (and background of selected text in those messages)</td>
    </tr>
    <tr>
      <td class="left">msgInDateFg</td>
      <td class="left">Inbox message time text</td>
    </tr>
    <tr>
      <td class="left">msgInDateFgSelected</td>
      <td class="left">Inbox selected message time text</td>
    </tr>
    <tr>
      <td class="left">msgInMonoFg</td>
      <td class="left">Inbox message monospace text (like a message sent with `test` text)</td>
    </tr>
    <tr>
      <td class="left">msgInReplyBarColor</td>
      <td class="left">Inbox message reply outline</td>
    </tr>
    <tr>
      <td class="left">msgInReplyBarSelColor</td>
      <td class="left">Inbox selected message reply outline</td>
    </tr>
    <tr>
      <td class="left">msgInServiceFg</td>
      <td class="left">Inbox message information text (like information about a forwarded message original sender)</td>
    </tr>
    <tr>
      <td class="left">msgInServiceFgSelected</td>
      <td class="left">Inbox selected message information text (like information about a forwarded message original sender)</td>
    </tr>
    <tr>
      <td class="left">msgInShadow</td>
      <td class="left">Inbox message shadow (below the bubble)</td>
    </tr>
    <tr>
      <td class="left">msgInShadowSelected</td>
      <td class="left">Inbox selected message shadow (below the bubble)</td>
    </tr>
    <tr>
      <td class="left">msgOutBg</td>
      <td class="left">Outbox message background</td>
    </tr>
    <tr>
      <td class="left">msgOutBgSelected</td>
      <td class="left">Outbox selected message background (and background of selected text in those messages)</td>
    </tr>
    <tr>
      <td class="left">msgOutDateFg</td>
      <td class="left">Outbox message time text</td>
    </tr>
    <tr>
      <td class="left">msgOutDateFgSelected</td>
      <td class="left">Outbox selected message time text</td>
    </tr>
    <tr>
      <td class="left">msgOutMonoFg</td>
      <td class="left">Outbox message monospace text</td>
    </tr>
    <tr>
      <td class="left">msgOutReplyBarColor</td>
      <td class="left">Outbox message reply outline</td>
    </tr>
    <tr>
      <td class="left">msgOutReplyBarSelColor</td>
      <td class="left">Outbox selected message reply outline</td>
    </tr>
    <tr>
      <td class="left">msgOutServiceFg</td>
      <td class="left">Outbox message information text (like information about a forwarded message original sender)</td>
    </tr>
    <tr>
      <td class="left">msgOutServiceFgSelected</td>
      <td class="left">Outbox message information text (like information about a forwarded message original sender)</td>
    </tr>
    <tr>
      <td class="left">msgOutShadow</td>
      <td class="left">Outbox message shadow (below the bubble)</td>
    </tr>
    <tr>
      <td class="left">msgOutShadowSelected</td>
      <td class="left">Outbox selected message shadow (below the bubble)</td>
    </tr>
    <tr>
      <td class="left">msgSelectOverlay</td>
      <td class="left">Overlay which is filling the media parts of selected messages (like in selected photo message)</td>
    </tr>
    <tr>
      <td class="left">msgServiceBg</td>
      <td class="left">Service message background (like in a service message about group title being changed) (adjusted)</td>
    </tr>
    <tr>
      <td class="left">msgServiceBgSelected</td>
      <td class="left">Service message selected text background (like in a service message about group title being changed) (adjusted)</td>
    </tr>
    <tr>
      <td class="left">msgServiceFg</td>
      <td class="left">Service message text (like date dividers or service message about the group title being changed)</td>
    </tr>
    <tr>
      <td class="left">msgStickerOverlay</td>
      <td class="left">Overlay which is filling the selected sticker message</td>
    </tr>
    <tr>
      <td class="left">msgWaveformInActive</td>
      <td class="left">Inbox voice message active waveform lines (like played part of currently playing voice message)</td>
    </tr>
    <tr>
      <td class="left">msgWaveformInActiveSelected</td>
      <td class="left">Inbox selected voice message active waveform lines (like played part of currently playing voice message)</td>
    </tr>
    <tr>
      <td class="left">msgWaveformInInactive</td>
      <td class="left">Inbox voice message inactive waveform lines (like upcoming part of currently playing voice message)</td>
    </tr>
    <tr>
      <td class="left">msgWaveformInInactiveSelected</td>
      <td class="left">Inbox selected voice message inactive waveform lines (like upcoming part of currently playing voice message)</td>
    </tr>
    <tr>
      <td class="left">msgWaveformOutActive</td>
      <td class="left">Outbox voice message active waveform lines (like played part of currently playing voice message)</td>
    </tr>
    <tr>
      <td class="left">msgWaveformOutActiveSelected</td>
      <td class="left">Outbox selected voice message active waveform lines (like played part of currently playing voice message)</td>
    </tr>
    <tr>
      <td class="left">msgWaveformOutInactive</td>
      <td class="left">Outbox voice message inactive waveform lines (like upcoming part of currently playing voice message)</td>
    </tr>
    <tr>
      <td class="left">msgWaveformOutInactiveSelected</td>
      <td class="left">Outbox selected voice message inactive waveform lines (like upcoming part of currently playing voice message)</td>
    </tr>
    <tr>
      <td class="left">notificationBg</td>
      <td class="left">Custom notification window background</td>
    </tr>
    <tr>
      <td class="left">notificationSampleCloseFg</td>
      <td class="left">Custom notifications settings box small sample close button placeholder</td>
    </tr>
    <tr>
      <td class="left">notificationSampleNameFg</td>
      <td class="left">Custom notifications settings box small sample name placeholder</td>
    </tr>
    <tr>
      <td class="left">notificationSampleTextFg</td>
      <td class="left">Custom notifications settings box small sample text placeholder</td>
    </tr>
    <tr>
      <td class="left">notificationSampleUserpicFg</td>
      <td class="left">Custom notifications settings box small sample userpic placeholder</td>
    </tr>
    <tr>
      <td class="left">notificationsBoxMonitorFg</td>
      <td class="left">Custom notifications settings box monitor color</td>
    </tr>
    <tr>
      <td class="left">notificationsBoxScreenBg</td>
      <td class="left">Custom notifications settings box monitor screen background</td>
    </tr>
    <tr>
      <td class="left">outlineButtonBg</td>
      <td class="left">Default left outlined button background (like shared media links in profiles)</td>
    </tr>
    <tr>
      <td class="left">outlineButtonBgOver</td>
      <td class="left">Default left outlined button background with mouse over</td>
    </tr>
    <tr>
      <td class="left">outlineButtonBgRipple</td>
      <td class="left">Default left outlined button ripple effect</td>
    </tr>
    <tr>
      <td class="left">outlineButtonOutlineFg</td>
      <td class="left">Default left outlined button left outline border</td>
    </tr>
    <tr>
      <td class="left">overviewCheckBg</td>
      <td class="left">Shared files / links checkbox background for not selected rows when some rows are selected</td>
    </tr>
    <tr>
      <td class="left">overviewCheckFg</td>
      <td class="left">Shared files / links checkbox icon for not selected rows when some rows are selected</td>
    </tr>
    <tr>
      <td class="left">overviewCheckFgActive</td>
      <td class="left">Shared files / links checkbox icon for selected rows</td>
    </tr>
    <tr>
      <td class="left">overviewPhotoSelectOverlay</td>
      <td class="left">Shared photos / videos / links fill for selected rows</td>
    </tr>
    <tr>
      <td class="left">photoCropFadeBg</td>
      <td class="left">Avatar crop box fade background (when choosing a new photo in Settings or for a group)</td>
    </tr>
    <tr>
      <td class="left">photoCropPointFg</td>
      <td class="left">Avatar crop box corner rectangles (when choosing a new photo in Settings or for a group)</td>
    </tr>
    <tr>
      <td class="left">placeholderFg</td>
      <td class="left">Default input field placeholder when field is not focused (like in phone input field when you log in)</td>
    </tr>
    <tr>
      <td class="left">placeholderFgActive</td>
      <td class="left">Default input field placeholder when field is focused</td>
    </tr>
    <tr>
      <td class="left">profileAdminStartFg</td>
      <td class="left">Group members list admin star icon</td>
    </tr>
    <tr>
      <td class="left">profileStatusFgOver</td>
      <td class="left">Group members list in group profile user last seen text with mouse over</td>
    </tr>
    <tr>
      <td class="left">profileVerifiedCheckBg</td>
      <td class="left">Profile verified check icon background</td>
    </tr>
    <tr>
      <td class="left">profileVerifiedCheckFg</td>
      <td class="left">Profile verified check icon tick</td>
    </tr>
    <tr>
      <td class="left">radialBg</td>
      <td class="left">Default radial loader background (like in Media Viewer when loading a photo)</td>
    </tr>
    <tr>
      <td class="left">radialFg</td>
      <td class="left">Default radial loader line (like in Media Viewer when loading a photo)</td>
    </tr>
    <tr>
      <td class="left">reportSpamBg</td>
      <td class="left">Report spam panel background (like a non contact user writes your for the first time)</td>
    </tr>
    <tr>
      <td class="left">reportSpamFg</td>
      <td class="left">Report spam panel text (when you send a report from that panel)</td>
    </tr>
    <tr>
      <td class="left">scrollBarBg</td>
      <td class="left">Default scroll bar current rectangle, the bar itself (like in chats list)</td>
    </tr>
    <tr>
      <td class="left">scrollBarBgOver</td>
      <td class="left">Default scroll bar current rectangle with mouse over it</td>
    </tr>
    <tr>
      <td class="left">scrollBg</td>
      <td class="left">Default scroll bar background</td>
    </tr>
    <tr>
      <td class="left">scrollBgOver</td>
      <td class="left">Default scroll bar background with mouse over the scroll bar</td>
    </tr>
    <tr>
      <td class="left">searchedBarBg</td>
      <td class="left">Search results bar background (in chats list, contacts box..)</td>
    </tr>
    <tr>
      <td class="left">searchedBarFg</td>
      <td class="left">Search results bar text (in chats list, contacts box..)</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22335155/7b0f4e92-e418-11e6-8032-926761cf216d.png">shadowFg</a></td>
      <td class="left">Most shadows (including opacity)</td>
    </tr>
    <tr>
      <td class="left">slideFadeOutBg</td>
      <td class="left">Slide animation (chat to profile) fade out filling</td>
    </tr>
    <tr>
      <td class="left">slideFadeOutShadowFg</td>
      <td class="left">Slide animation (chat to profile) fade out right section shadow</td>
    </tr>
    <tr>
      <td class="left">sliderBgActive</td>
      <td class="left">Default slider active bar (like in Settings when you choose interface scale or custom notifications count)</td>
    </tr>
    <tr>
      <td class="left">sliderBgInactive</td>
      <td class="left">Default slider not active bar (like in Settings when you choose interface scale or custom notifications count)</td>
    </tr>
    <tr>
      <td class="left">smallCloseIconFg</td>
      <td class="left">Small X icon (like in Show all sessions box to the right for sessions termination)</td>
    </tr>
    <tr>
      <td class="left">smallCloseIconFgOver</td>
      <td class="left">Small X icon with mouse over</td>
    </tr>
    <tr>
      <td class="left">stickerPanDeleteBg</td>
      <td class="left">Delete X button background for custom sent stickers in stickers panel (legacy)</td>
    </tr>
    <tr>
      <td class="left">stickerPanDeleteFg</td>
      <td class="left">Delete X button icon for custom sent stickers in stickers panel (legacy)</td>
    </tr>
    <tr>
      <td class="left">stickerPreviewBg</td>
      <td class="left">Sticker and GIF preview background (when you press and hold on a sticker)</td>
    </tr>
    <tr>
      <td class="left">titleBg</td>
      <td class="left">Custom window title background when window is inactive</td>
    </tr>
    <tr>
      <td class="left">titleBgActive</td>
      <td class="left">Custom window title background when window is active</td>
    </tr>
    <tr>
      <td class="left">titleButtonBg</td>
      <td class="left">Custom window title minimize/maximize/restore button background when window is inactive (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonBgActive</td>
      <td class="left">Custom window title minimize/maximize/restore button background when window is active (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonBgActiveOver</td>
      <td class="left">Custom window title minimize/maximize/restore button background with mouse over when window is active (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonBgOver</td>
      <td class="left">Custom window title minimize/maximize/restore button background with mouse over when window is inactive (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseBg</td>
      <td class="left">Custom window title close button background when window is inactive (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseBgActive</td>
      <td class="left">Custom window title close button background when window is active (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseBgActiveOver</td>
      <td class="left">Custom window title close button background with mouse over when window is active (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseBgOver</td>
      <td class="left">Custom window title close button background with mouse over when window is inactive (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseFg</td>
      <td class="left">Custom window title close button icon when window is inactive (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseFgActive</td>
      <td class="left">Custom window title close button icon when window is active (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseFgActiveOver</td>
      <td class="left">Custom window title close button icon with mouse over when window is active (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseFgOver</td>
      <td class="left">Custom window title close button icon with mouse over when window is inactive (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonFg</td>
      <td class="left">Custom window title minimize/maximize/restore button icon when window is inactive (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonFgActive</td>
      <td class="left">Custom window title minimize/maximize/restore button icon when window is active (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonFgActiveOver</td>
      <td class="left">Custom window title minimize/maximize/restore button icon with mouse over when window is active (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleButtonFgOver</td>
      <td class="left">Custom window title minimize/maximize/restore button icon with mouse over when window is inactive (Windows only)</td>
    </tr>
    <tr>
      <td class="left">titleFg</td>
      <td class="left">Custom window title text when window is inactive (macOS only)</td>
    </tr>
    <tr>
      <td class="left">titleFgActive</td>
      <td class="left">Custom window title text when window is active (macOS only)</td>
    </tr>
    <tr>
      <td class="left">titleShadow</td>
      <td class="left">One pixel line shadow at the bottom of custom window title</td>
    </tr>
    <tr>
      <td class="left">toastBg</td>
      <td class="left">Toast notification background (like when you click on your t.me link when editing your username)</td>
    </tr>
    <tr>
      <td class="left">toastFg</td>
      <td class="left">Toast notification text (like when you click on your t.me link when editing your username)</td>
    </tr>
    <tr>
      <td class="left">tooltipBg</td>
      <td class="left">Tooltip background (like when you put mouse over the message timestamp and wait)</td>
    </tr>
    <tr>
      <td class="left">tooltipBorderFg</td>
      <td class="left">Tooltip border</td>
    </tr>
    <tr>
      <td class="left">tooltipFg</td>
      <td class="left">Tooltip text</td>
    </tr>
    <tr>
      <td class="left">topBarBg</td>
      <td class="left">Top bar background (in chat view, media overview..)</td>
    </tr>
    <tr>
      <td class="left">trayCounterBg</td>
      <td class="left">Tray icon counter background</td>
    </tr>
    <tr>
      <td class="left">trayCounterBgMacInvert</td>
      <td class="left">Tray icon counter background when tray icon is pressed or when dark theme of macOS is used (macOS only)</td>
    </tr>
    <tr>
      <td class="left">trayCounterBgMute</td>
      <td class="left">Tray icon counter background if all unread messages are muted</td>
    </tr>
    <tr>
      <td class="left">trayCounterFg</td>
      <td class="left">Tray icon counter text</td>
    </tr>
    <tr>
      <td class="left">trayCounterFgMacInvert</td>
      <td class="left">Tray icon counter text when tray icon is pressed or when dark theme of macOS is used (macOS only)</td>
    </tr>
    <tr>
      <td class="left">videoPlayIconBg</td>
      <td class="left">Other video play icon background (like when a link to a vimeo video with a webpage preview is sent)</td>
    </tr>
    <tr>
      <td class="left">videoPlayIconFg</td>
      <td class="left">Other video play icon arrow (like when a link to a vimeo video with a webpage preview is sent)</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22333709/6b4537ca-e412-11e6-89ae-359f9a2626ba.png">windowActiveTextFg</a></td>
      <td class="left">Fallback for active text like online status</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22325908/715ed9f8-e3eb-11e6-8318-9fabba052eaf.png">windowBg</a></td>
      <td class="left">Fallback for background</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22326800/2ee709b6-e3ef-11e6-9963-d839b5f2118a.png">windowBgActive</a></td>
      <td class="left">Fallback for blue filled active areas</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22325935/9c641b7c-e3eb-11e6-9c18-69ee4c70f064.png">windowBgOver</a></td>
      <td class="left">Fallback for background with mouse over</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22325403/cbf0bfe2-e3e8-11e6-847a-8f5459f46c9f.png">windowBgRipple</a></td>
      <td class="left">Fallback for ripple effect</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22326801/2f144660-e3ef-11e6-834e-4e51e33fdc0f.png">windowBoldFg</a></td>
      <td class="left">Fallback for bold text</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22326802/2f201bb6-e3ef-11e6-8e50-d64c882fbe69.png">windowBoldFgOver</a></td>
      <td class="left">Fallback for bold text with mouse over</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22325954/bd014350-e3eb-11e6-82c9-9a1decf2dc04.png">windowFg</a></td>
      <td class="left">Fallback for text</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22326803/2f44c52e-e3ef-11e6-90d1-e3cefdf7a4b8.png">windowFgActive</a></td>
      <td class="left">Fallback for text on active areas</td>
    </tr>
    <tr>
      <td class="left">windowFgOver</td>
      <td class="left">Fallback for text with mouse over</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22333710/6b4eff80-e412-11e6-801b-8cc2d0453fa1.png">windowShadowFg</a></td>
      <td class="left">Fallback for shadow</td>
    </tr>
    <tr>
      <td class="left">windowShadowFgFallback</td>
      <td class="left">Fallback for shadow without opacity</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22326539/1bc0e8f8-e3ee-11e6-8195-5f9a54165389.png">windowSubTextFg</a></td>
      <td class="left">Fallback for additional text</td>
    </tr>
    <tr>
      <td class="left"><a href="https://cloud.githubusercontent.com/assets/6047296/22326542/1ecc7e5e-e3ee-11e6-9cd3-a2bc38f81d73.png">windowSubTextFgOver</a></td>
      <td class="left">Fallback for additional text with mouse over</td>
    </tr>
    <tr>
      <td class="left">youtubePlayIconBg</td>
      <td class="left">Youtube play icon background (when a link to a youtube video with a webpage preview is sent)</td>
    </tr>
    <tr>
      <td class="left">youtubePlayIconFg</td>
      <td class="left">Youtube play icon arrow (when a link to a youtube video with a webpage preview is sent)</td>
    </tr>
  </tbody>
</table>

_This reference wiki ends here._