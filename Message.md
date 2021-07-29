## Message

### Functions

[send](#sendcontent)<br>
[sendEmbed](#sendembedtitle-description-footer-color-fields)<br>
errorMessage<br>
makeSay<br>
makeKick<br>
makeBan<br>
makeStartGiveaway<br>
makeRerollGiveaway<br>
makeEndGiveaway<br>
isSupportedLanguage<br>
setLanguage<br>
setPrefix<br>
translate

### Propreties
- Soon ...

***
### .send(content)<br>

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| content | String | no | none | Send a message to a channel |

### .sendEmbed(title, description, footer, color, fields)<br>

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| title | String | yes | none | Define the title of embed |
| description | String | yes | none | Define the description of embed |
| footer | String | yes | none | Define the footer of embed |
| color | Color | yes | #fff | Define the color of embed |
| fields | JSON | yes | none | Add fields to embed |