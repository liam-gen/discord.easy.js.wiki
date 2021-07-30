## Message

### Functions

[send](#sendcontent)<br>
[sendEmbed](#sendembedtitle-description-footer-color-fields)<br>
[errorMessage](#errormessageerror_content)<br>
[makeSay](#makesay)<br>
[makeKick](#makekickkickmessage-permission)<br>
[makeBan](#makebanbanmessage-permission)<br>
[makeStartGiveaway](#makestartgiveawaypermission-donemsg)<br>
[makeRerollGiveaway](#makererollgiveawaypermission-donemsg)<br>
[makeEndGiveaway](#makeendgiveawaypermission-donemsg)<br>
[isSupportedLanguage](#issupportedlanguagelanguage)<br>
[setLanguage](#setlanguagelanguage)<br>
[setPrefix](#setprefixprefix)<br>
[translate](#translate)

### Propreties
- Soon ...

***
### .send(content)<br>

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| content | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String)| no | none | Send a message to a channel |

***

### .sendEmbed(title, description, footer, color, fields)<br>

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| title | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String)| yes | none | Define the title of embed |
| description | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) | yes | none | Define the description of embed |
| footer | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) | yes | none | Define the footer of embed |
| color | Color | yes | #fff | Define the color of embed |
| fields | [JSON](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Json) | yes | none | Add fields to embed |

***

### .errorMessage(error_content)

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| error_content | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) | no | none | Return error embed |

***

### .makeSay(noArgsMsg)

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| noArgsMsg | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) | yes | :x: You must fill in arguments. | Return this message if no argument is given

***

### .makeKick(kickMessage, permission)

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| kickMessage | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) | yes | I have kicked $user | Send a message when the user is kicked |
| permission | [Permission](https://github.com/liam-gen/discord.easy.js/wiki/Permissions) | yes | [KICK_MEMBERS](https://github.com/liam-gen/discord.easy.js/wiki/Permissions#kick_members) | Check if a user has this permission |

***

### .makeBan(banMessage, permission)

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| banMessage | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) | yes | I have banned $user | Send a message when the user is banned |
| permission | [Permission](https://github.com/liam-gen/discord.easy.js/wiki/Permissions) | yes | [BAN_MEMBERS](https://github.com/liam-gen/discord.easy.js/wiki/Permissions#ban_members) | Check if a user has this permission |

***

### .makeStartGiveaway(permission, doneMsg)

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| permission | [Permission](https://github.com/liam-gen/discord.easy.js/wiki/Permissions) | yes | none | Check if a user has this permission |
| doneMsg | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) | yes | I started a giveaway in the channel $channel | Send a message when the giveaway is start | 

***

### .makeRerollGiveaway(permission, doneMsg)

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| permission | [Permission](https://github.com/liam-gen/discord.easy.js/wiki/Permissions) | yes | none | Check if a user has this permission |
| doneMsg | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) | yes | Giveaway rerolled! | Send a message when the giveaway is reroll | 

***

### .makeEndGiveaway(permission, doneMsg)

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| permission | [Permission](https://github.com/liam-gen/discord.easy.js/wiki/Permissions) | yes | none | Check if a user has this permission |
| doneMsg | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) | yes | Giveaway will end in less than $time seconds... | Send a message when the giveaway is end | 

***

### .isSupportedLanguage(language)


| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION | SORTIE |
| ------|-----|-----|-----|-----|-----|
| language | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String)| no | none | Check if the language exists | [Boolean](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Boolean) |

***

### .setLanguage(language)

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION |
| ------|-----|-----|-----|-----|
| language | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String)| no | none | Set the bot language |

***

### .setPrefix(prefix)

| PARAMETER | TYPE | OPTIONAL | DEFAULT | DESCRIPTION | MAX CHARACTERS |
| ------|-----|-----|-----|-----|-----|
| prefix | [String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String)| no | none | Set the bot prefix | 3 |

***

### .translate()

| DESCRIPTION |
| ------|
|Translate the given text. Argument 1: from. Argument 2: to. Argument 3 to character limitation: text to translate|