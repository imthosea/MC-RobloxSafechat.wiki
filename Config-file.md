### Config file
The config file is located in the safechat folder under `<minecraft dir>/config/robloxsafechat/config.json`.  
Usually, you shouldn't need to modify this file because there is an in-game settings GUI:  
<img src="https://github.com/TinyGamesCoding/MC-Safechat/assets/104597976/dd7c0c13-18f4-4c7f-97bd-9f4cd9892116" width="150"><p>

The default values are as follows: 
```json
{
  "scale": 0.8,
  "groups_are_also_texts": false,
  "show_arrows_next_to_groups": true,
  "instantly_send": true,
  "flip_groups": true,
  "close_after_send": true,
  "min_text_scale_for_scrolling": 0.7
}
```

`scale` - self-explanatory. There are no boundary checks for reading from the JSON file, however I'd recommend you keep it between 0.4 and 1.3, bigger or smaller depending on your GUI scale.  
`groups_are_also_texts` - If this is enabled, you can click on a group's button to paste it into chat like a normal text. If disabled, clicking a group will close the safechat menu. **Does not affect settings buttons.**  
`show_arrows_next_to_groups` - Also self-explanatory. If enabled, turns a group named `Hello` into `< Hello`.  
`instantly_send` - If enabled, clicking a message will automatically send it as you in chat. If disabled, it will be pasted into your chat box like pasting your clipboard. Disable to prevent accidents.  
`flip_groups` - If enabled, groups will be displayed in the opposite order than what they are read from the messages file. **Also does not affect settings buttons.**  
`close_after_send` - If enabled, the safechat menu (not the entire chat menu!) will be closed after a chat or group is selected.  
`min_text_scale_for_scrolling` - If the button's width divided by text's width is this or smaller, a tooltip will be displayed to assist visibility. The smaller the value, the smaller the text must be for a tooltip to be displayed. Unaffected by scale.