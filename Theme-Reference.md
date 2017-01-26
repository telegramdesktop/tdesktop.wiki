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
      <th scope="col" class="left">Illustration</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="left">activeButtonBg</td>
      <td class="left">Currently selected button background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">activeButtonBgOver</td>
      <td class="left">Mouse over currently selected button background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">activeButtonBgRipple</td>
      <td class="left">Primary button background color (and active chat) - Press & hold </td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">activeButtonFg</td>
      <td class="left">Currently selected button text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">activeButtonFgOver</td>
      <td class="left">Mouse over currently selected button text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">activeButtonSecondaryFg</td>
      <td class="left">Counter color on primary button</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">activeButtonSecondaryFgOver</td>
      <td class="left">Counter color on primary button (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">activeLineFg</td>
      <td class="left">Active input field line color (normal)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">activeLineFgError</td>
      <td class="left">Active input field line color (error)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">attentionButtonBgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">attentionButtonBgRipple</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">attentionButtonFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">attentionButtonFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxBg</td>
      <td class="left">Popup windows background color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxSearchBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxSearchCancelIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxSearchCancelIconFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxTextFg</td>
      <td class="left">Popup windows text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxTextFgError</td>
      <td class="left">Popup windows "bad" text (e.g. "Username already taken")</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxTextFgGood</td>
      <td class="left">Popup windows "good" text (e.g. "Username available")</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxTitleAdditionalFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxTitleCloseFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxTitleCloseFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">boxTitleFg</td>
      <td class="left">Popup windows titles color (sessions, contacts...)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">cancelIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">cancelIconFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">checkboxFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">contactsBg</td>
      <td class="left">Contacts list background color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">contactsBgOver</td>
      <td class="left">Contacts list mouse over background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">contactsNameFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">contactsStatusFg</td>
      <td class="left">Contacts list last seen</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">contactsStatusFgOnline</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">contactsStatusFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsBg</td>
      <td class="left">Chats list background color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsBgActive</td>
      <td class="left">Active chat color (in chats list)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsBgOver</td>
      <td class="left">Inactive chat color on hover</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsChatIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsChatIconFgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsChatIconFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsDateFg</td>
      <td class="left">Chats list date text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsDateFgActive</td>
      <td class="left">Active chat date color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsDateFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsDraftFg</td>
      <td class="left">"Draft" word</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsDraftFgActive</td>
      <td class="left">"Draft" word when chat is selected</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsDraftFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsForwardBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsForwardFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsMenuIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsMenuIconFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsNameFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsNameFgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsNameFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsSendingIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsSendingIconFgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsSendingIconFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsSentIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsSentIconFgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsSentIconFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsTextFg</td>
      <td class="left">Chats list message preview text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgActive</td>
      <td class="left">Active chat message preview color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgService</td>
      <td class="left">Chats list message preview sender name</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgServiceActive</td>
      <td class="left">Active chat service messages color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsTextFgServiceOver</td>
      <td class="left">Mouse over chats list message preview sender name</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBg</td>
      <td class="left">Chats list unread counter background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgMuted</td>
      <td class="left">Unread counter (for muted chats) + pins color(?)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgMutedActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgMutedOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadBgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadFg</td>
      <td class="left">Unread counter text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadFgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsUnreadFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconBg</td>
      <td class="left">Verification icon background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconBgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconBgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconFg</td>
      <td class="left">Verification icon check color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconFgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">dialogsVerifiedIconFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">emojiPanBg</td>
      <td class="left">Sticker panel background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">emojiPanCategories</td>
      <td class="left">Sticker panel bottom bar background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">emojiPanHeaderBg</td>
      <td class="left">Sticker panel top bar background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">emojiPanHeaderFg</td>
      <td class="left">Sticker panel title text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">filterInputBorderFg</td>
      <td class="left">Search field border</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">filterInputInactiveBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyCaptionInFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyCaptionOutFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyComposeAreaBg</td>
      <td class="left">Text input field background </td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyComposeAreaFg</td>
      <td class="left">Text color in "Type your message" field</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyComposeAreaFgService</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyComposeButtonBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyComposeButtonBgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyComposeButtonBgRipple</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyComposeIconFg</td>
      <td class="left">Text input field: Paperclip and Smile icons</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyComposeIconFgOver</td>
      <td class="left">Text input field: Paperclip and Smile icons (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileInIconFg</td>
      <td class="left">Uploading/downloading icons?</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileInIconFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileInRadialFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileInRadialFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileNameInFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileNameOutFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileOutIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileOutIconFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileOutRadialFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileOutRadialFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileThumbIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileThumbIconFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileThumbRadialFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyFileThumbRadialFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyForwardChooseBg</td>
      <td class="left">"Choose recipient" BACKGROUND color (forwarding)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyForwardChooseFg</td>
      <td class="left">"Choose recipient" TEXT color (forwarding)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyIconFgInverted</td>
      <td class="left">"Checks" on stickers (outgoing)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyOutIconFg</td>
      <td class="left">"Eye" and "Checks" color for outgoing messages (selected)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyOutIconFgSelected</td>
      <td class="left">"Eye" and "Checks" color for outgoing messages (selected)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer1NameFg</td>
      <td class="left">Group chat sender name - Orange</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer1UserpicBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer2NameFg</td>
      <td class="left">Green</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer2UserpicBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer3NameFg</td>
      <td class="left">Gold</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer3UserpicBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer4NameFg</td>
      <td class="left">Light green</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer4UserpicBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer5NameFg</td>
      <td class="left">Violet</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer5UserpicBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer6NameFg</td>
      <td class="left">"Raspberry"</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer6UserpicBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer7NameFg</td>
      <td class="left">Cyan</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer7UserpicBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer8NameFg</td>
      <td class="left">One more orange?!</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeer8UserpicBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPeerUserpicFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyPinnedBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyReplyBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyReplyCancelFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyReplyCancelFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyReplyIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyScrollBarBg</td>
      <td class="left">Scrollbar (history view) background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyScrollBarBgOver</td>
      <td class="left">Scrollbar (history view) background (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyScrollBg</td>
      <td class="left">Scrollbar (history view) current position background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyScrollBgOver</td>
      <td class="left">Scrollbar (history view) current position background (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historySendIconFg</td>
      <td class="left">Text input field: Send icon</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historySendIconFgOver</td>
      <td class="left">Text input field: Send icon (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historySendingInIconFg</td>
      <td class="left">"Clock" icon while sending file (incoming)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historySendingInvertedIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historySendingOutIconFg</td>
      <td class="left">"Clock" icon while sending file (outgoing)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historySystemBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historySystemBgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historySystemFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyTextInFg</td>
      <td class="left">Incoming messages TEXT color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyTextOutFg</td>
      <td class="left">Outgoing messages TEXT color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyToDownBg</td>
      <td class="left">"Scroll to bottom" button background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyToDownBgOver</td>
      <td class="left">"Scroll to bottom" button background (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyToDownBgRipple</td>
      <td class="left">"Scroll to bottom" button background (press & hold)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyToDownFg</td>
      <td class="left">"Scroll to bottom" internal icon color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyToDownFgOver</td>
      <td class="left">"Scroll to bottom" internal icon color (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyToDownShadow</td>
      <td class="left">"Scroll to bottom" button shadow</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyUnreadBarBg</td>
      <td class="left">Unread messages bar background color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyUnreadBarBorder</td>
      <td class="left">Unread messages bar border color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">historyUnreadBarFg</td>
      <td class="left">Unread messages bar text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">imageBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">imageBgTransparent</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">inputBorderFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introCoverBottomBg</td>
      <td class="left">Gradient start at the bottom of the login screen</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introCoverIconsFg</td>
      <td class="left">Icons and clouds colors</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introCoverPlaneInner</td>
      <td class="left">Plane color inside</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introCoverPlaneOuter</td>
      <td class="left">Plane color outside</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introCoverPlaneTop</td>
      <td class="left">Main plane color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introCoverPlaneTrace</td>
      <td class="left">Plane trace</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introCoverTopBg</td>
      <td class="left">Gradient finish at the top of the login screen</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introDescriptionFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introErrorFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">introTitleFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">layerBg</td>
      <td class="left">Current chat tint when forwarding message</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">lightButtonBg</td>
      <td class="left">Secondary button background color (default)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">lightButtonBgOver</td>
      <td class="left">Secondary button background color (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">lightButtonBgRipple</td>
      <td class="left">Secondary button background color (press & hold)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">lightButtonFg</td>
      <td class="left">Secondary button text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">lightButtonFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mainMenuBg</td>
      <td class="left">Left menu background (lower part, not buttons)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mainMenuCoverBg</td>
      <td class="left">Left menu background (upper part)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mainMenuCoverFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaInFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaInFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaOutFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaOutFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaPlayerActiveFg</td>
      <td class="left">Clickable Next song/Prev song button in music player</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaPlayerBg</td>
      <td class="left">Music player background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaPlayerDisabledFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaPlayerInactiveFg</td>
      <td class="left">"Disabled" Next song/Prev song button in music player</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewBg</td>
      <td class="left">Background for all content types in media view window</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewCaptionBg</td>
      <td class="left">Background for caption in media preview window</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewCaptionFg</td>
      <td class="left">Caption text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewControlBg</td>
      <td class="left">Background for arrows and close button in media view window</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewControlFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewFileBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewFileBlueCornerFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewFileExtFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewFileGreenCornerFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewFileNameFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewFileRedCornerFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewFileSizeFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewFileYellowCornerFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewMenuBg</td>
      <td class="left">Menu background in media view menu</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewMenuBgOver</td>
      <td class="left">Menu items (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewMenuBgRipple</td>
      <td class="left">Menu items (press & hold)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewMenuFg</td>
      <td class="left">Text color in media view menu</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackActive</td>
      <td class="left">Controls color in video preview (default)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackActiveOver</td>
      <td class="left">Controls color in video preview (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackIconFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackInactive</td>
      <td class="left">Timeline color (default)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackInactiveOver</td>
      <td class="left">Timeline color (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewPlaybackProgressFg</td>
      <td class="left">Time color in video preview</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewSaveMsgBg</td>
      <td class="left">'Something was saved to % folder' message background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewSaveMsgFg</td>
      <td class="left">'Something was saved to % folder' message text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewTextLinkFg</td>
      <td class="left">Links color in captions </td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewTransparentBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewTransparentFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">mediaviewVideoBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">membersAboutLimitFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">menuBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">menuBgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">menuBgRipple</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">menuFgDisabled</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">menuIconFg</td>
      <td class="left">Icons color (left menu button, scroll down, paperclip..)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">menuIconFgOver</td>
      <td class="left">Icons color on hover (left menu button, scroll down, paperclip..)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">menuSeparatorFg</td>
      <td class="left">(unknown)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">menuSubmenuArrowFg</td>
      <td class="left">(unknown)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgBotKbIconFg</td>
      <td class="left">Inline button icon color (URL Buttons, for example)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgBotKbOverBgAdd</td>
      <td class="left">Inline button (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgBotKbRippleBg</td>
      <td class="left">Inline button (press & hold)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgDateImgBg</td>
      <td class="left">Download / play / etc overlay backgrounds</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgDateImgBgOver</td>
      <td class="left">Mouse over download / play / etc overlay backgrounds</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgDateImgBgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgDateImgFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile1Bg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile1BgDark</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile1BgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile1BgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile2Bg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile2BgDark</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile2BgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile2BgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile3Bg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile3BgDark</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile3BgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile3BgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile4Bg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile4BgDark</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile4BgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFile4BgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileInBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileInBgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileInBgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileOutBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileOutBgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileOutBgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileThumbLinkInFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileThumbLinkInFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileThumbLinkOutFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgFileThumbLinkOutFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgImgReplyBarColor</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInBg</td>
      <td class="left">Incoming message background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInBgSelected</td>
      <td class="left">Selected incoming message background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInDateFg</td>
      <td class="left">Incoming message date text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInDateFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInMonoFg</td>
      <td class="left">Monowidth font / incoming msg</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInReplyBarColor</td>
      <td class="left">Incoming msg: vertical bar next to reply</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInReplyBarSelColor</td>
      <td class="left">Incoming msg: vertical bar next to reply (selected)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInServiceFg</td>
      <td class="left">Incoming reply quoted name</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInServiceFgSelected</td>
      <td class="left">Selected incoming reply quoted name</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInShadow</td>
      <td class="left">Incoming message box shadow</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgInShadowSelected</td>
      <td class="left">Selected incoming message box shadow</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutBg</td>
      <td class="left">Outgoing message background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutBgSelected</td>
      <td class="left">Selected outgoing message background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutDateFg</td>
      <td class="left">Outgoing message date text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutDateFgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutMonoFg</td>
      <td class="left">Monowidth font / outgoing msg</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutReplyBarColor</td>
      <td class="left">Outgoing msg: vertical bar next to reply</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutReplyBarSelColor</td>
      <td class="left">Outgoing msg: vertical bar next to reply (selected)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutServiceFg</td>
      <td class="left">Outgoing reply quoted name</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutServiceFgSelected</td>
      <td class="left">Selected outgoing reply quoted name</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutShadow</td>
      <td class="left">Outgoing message box shadow</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgOutShadowSelected</td>
      <td class="left">Selected outgoing message box shadow</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgSelectOverlay</td>
      <td class="left">Selected media (images...) overlay</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgServiceBg</td>
      <td class="left">Service messages BACKGROUND color (join, left etc)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgServiceBgSelected</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgServiceFg</td>
      <td class="left">Service messages TEXT color (join, left etc)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgStickerOverlay</td>
      <td class="left">Selected sticker overlay</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgWaveformInActive</td>
      <td class="left">Incoming Voice "heard" part</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgWaveformInActiveSelected</td>
      <td class="left">Selected incoming Voice "heard" part</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgWaveformInInactive</td>
      <td class="left">Incoming Voice "unheard" part</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgWaveformInInactiveSelected</td>
      <td class="left">Selected incoming Voice "unheard" part</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgWaveformOutActive</td>
      <td class="left">Outgoing Voice "heard" part</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgWaveformOutActiveSelected</td>
      <td class="left">Selected outgoing Voice "heard" part</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgWaveformOutInactive</td>
      <td class="left">Outgoing Voice "unheard" part</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">msgWaveformOutInactiveSelected</td>
      <td class="left">Selected outgoing Voice "unheard" part</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">notificationBg</td>
      <td class="left">Notification background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">notificationSampleCloseFg</td>
      <td class="left">Sample notifications close button color (Settings > Notifications position and count)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">notificationSampleNameFg</td>
      <td class="left">Sample notifications name color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">notificationSampleTextFg</td>
      <td class="left">Sample notifications message text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">notificationSampleUserpicFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">notificationsBoxMonitorFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">notificationsBoxScreenBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">outlineButtonBg</td>
      <td class="left">Buttons background in profiles (shared media)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">outlineButtonBgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">outlineButtonBgRipple</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">outlineButtonOutlineFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">overviewCheckBg</td>
      <td class="left">Circle background for check in shared media (default)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">overviewCheckFg</td>
      <td class="left">Circle background for check in shared media (selected file)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">overviewCheckFgActive</td>
      <td class="left">Check color for selected files in shared media</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">overviewPhotoSelectOverlay</td>
      <td class="left">Overlay color for selected files in shared media</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">photoCropFadeBg</td>
      <td class="left">"Out-of-bounds" area in photo cropping (avatars etc...)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">photoCropPointFg</td>
      <td class="left">Photo crop "corners" (which you drag to crop photo)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">placeholderFg</td>
      <td class="left">Inactive input box placeholder text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">placeholderFgActive</td>
      <td class="left">Active input box placeholder text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">profileAdminStartFg</td>
      <td class="left">Star color for group/channhel admins and moderators (look in members list)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">profileStatusFgOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">profileVerifiedCheckBg</td>
      <td class="left">Check background color for verified accounts (on profile page)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">profileVerifiedCheckFg</td>
      <td class="left">Check color for verified accounts (on profile page)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">radialBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">radialFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">reportSpamBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">reportSpamFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">scrollBarBg</td>
      <td class="left">Scrollbar (chats list) current position</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">scrollBarBgOver</td>
      <td class="left">Mouse over scrollbar (chats list) current position</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">scrollBg</td>
      <td class="left">Scrollbar (chats list) background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">scrollBgOver</td>
      <td class="left">Mouse over scrollbar (chats list) background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">searchedBarBg</td>
      <td class="left">Search results window background color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">searchedBarBorder</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">searchedBarFg</td>
      <td class="left">Search results text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">shadowFg</td>
      <td class="left">Internal border shadows</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">slideFadeOutBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">slideFadeOutShadowFg</td>
      <td class="left">Window slide animation shadow</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">sliderBgActive</td>
      <td class="left">Active media player button (prev/next song)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">sliderBgInactive</td>
      <td class="left">Inactive media player button (prev/next song)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">smallCloseIconFg</td>
      <td class="left">Notification close button (default)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">smallCloseIconFgOver</td>
      <td class="left">Notification close button (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">stickerPanDeleteBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">stickerPanDeleteFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">stickerPreviewBg</td>
      <td class="left">Sticker preview background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleBg</td>
      <td class="left">Title bar color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleBgActive</td>
      <td class="left">Title bar color when Telegram window is focused</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonBg</td>
      <td class="left">Title bar min/max/close buttons background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonBgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonBgActiveOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonBgOver</td>
      <td class="left">Title bar min/max background (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseBgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseBgActiveOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseBgOver</td>
      <td class="left">Close button background (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseFgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseFgActiveOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonCloseFgOver</td>
      <td class="left">Close button icon color (hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonFg</td>
      <td class="left">Title bar buttons(min/max/close)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonFgActive</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonFgActiveOver</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleButtonFgOver</td>
      <td class="left">Title bar min/max icons </td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleFg</td>
      <td class="left">Inactive title bar text (Mac)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleFgActive</td>
      <td class="left">Active title bar text (Mac)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">titleShadow</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">toastBg</td>
      <td class="left">Video player control block background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">toastFg</td>
      <td class="left">Video player control block text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">tooltipBg</td>
      <td class="left">Tooltip background (hover on message sent time)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">tooltipBorderFg</td>
      <td class="left">Tooltip border color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">tooltipFg</td>
      <td class="left">Tooltip text color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">topBarBg</td>
      <td class="left">Chat header background</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">trayCounterBg</td>
      <td class="left">Unread messages counter background in tray (not muted, default red)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">trayCounterBgMacInvert</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">trayCounterBgMute</td>
      <td class="left">Unread messages counter background in tray (muted, default gray)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">trayCounterFg</td>
      <td class="left">Unread messages counter text (number)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">trayCounterFgMacInvert</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">videoPlayIconBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">videoPlayIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowActiveTextFg</td>
      <td class="left">Online status, links, recording cancel, etc</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowBg</td>
      <td class="left">Window backgrounds</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowBgActive</td>
      <td class="left">Active button background (+ checkboxes background)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowBgOver</td>
      <td class="left">Search field background + buttons color in context menu</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowBgRipple</td>
      <td class="left">Inactive chat in chats list (press & hold)</td>
      <td class="left"><a target="_blank" href="https://cloud.githubusercontent.com/assets/6047296/22325403/cbf0bfe2-e3e8-11e6-847a-8f5459f46c9f.png">View</a></td>
    </tr>
    <tr>
      <td class="left">windowBoldFg</td>
      <td class="left">Bold font (titles in Settings, Left menu options)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowBoldFgOver</td>
      <td class="left">Mouse over chats list chat name text (+ Left menu options on hover)</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowFg</td>
      <td class="left">Main text / chat text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowFgActive</td>
      <td class="left">Active selected chats list text / button text + checkboxes' "ticks" color</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowFgOver</td>
      <td class="left">black: fallback for over text color</td>
      <td class="left">?</td>
    </tr>
    <tr>
      <td class="left">windowShadowFg</td>
      <td class="left">Window border shadows</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowShadowFgFallback</td>
      <td class="left">Notification border</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowSubTextFg</td>
      <td class="left">Chats list message preview text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">windowSubTextFgOver</td>
      <td class="left">Mouse over chats list message preview text</td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">youtubePlayIconBg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
    <tr>
      <td class="left">youtubePlayIconFg</td>
      <td class="left"></td>
      <td class="left"></td>
    </tr>
  </tbody>
</table>