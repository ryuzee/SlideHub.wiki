## Site Settings

| key                         | description                                   | value   |
| ---                         | -----------                                   | ------- |
| site.display_login_link     | Display login link                            | 1 / 0   |
| site.only_admin_can_upload  | Only administrator can upload slide decks     | 1 / 0   |
| site.signup_enabled         | Users can create their accounts by themselves | 1 / 0   | 
| site.name                   | Site Name                                     | String  |
| site.header_inverse         | Use black header                              | 1 / 0   |


## Custom Contents Settings

| key | description | value |
| --- | ----------- | ------- |
| custom_content.center_bottom | additional texts or html displayed at the bottom of the screen | String | 
| custom_content.center_top    | additional texts or html displayed at the top of the screen | String | 
| custom_content.right_top     | additional texts or html displayed at the right of the screen | String | 
| custom_content.header_menus  | additional menus at the header | json (See sample below) |

### custom_content.header_menus sample

```
[
{"label": "Ryuzee.com", "url": "http://www.ryuzee.com/"},
{"label": "Attractor, Inc", "url": "https://www.attractor.co.jp/"}
]
```