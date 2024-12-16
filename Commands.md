# Commands
Commands include **chat** commands (the most primitive, entered after the prefix), **slash** commands (aka application commands, recommended by Disord), command **menus** (drop-down list of messages/users)

## File structure
```
.
└─ src/
   └─ commands/
      ├─ chat/
      │  └─ your-cmd.ts
      ├─ menu
      └─ slash
```
If you want to exclude the command and not use it, specify the prefix `.` before the file name.  
Example:  `.testcmd.ts`

## Template
### Chat
```js
import { ChannelType, Client, Message } from 'discord.js';
import { Command } from '../../types.js';

export default <Command> {
    name: 'ping',
    description: 'Ping-pong. Yeee',

    run: async (client: Client, message: Message) => {
        if (message.channel.type != ChannelType.GuildText) return; // work only in guild chat channels

        message.reply('Pong! Nice CODE, bro');
    }
};
```
**Result:**  
![i.imgur.com/aW0MgVF.png](https://i.imgur.com/aW0MgVF.png)

### Menu
```js
import { ApplicationCommandType, Client, MessageContextMenuCommandInteraction } from 'discord.js';
import { MenuCommand } from '../../types.js';

export default <MenuCommand> {
    name: 'Send Joke',
    type: ApplicationCommandType.User,

    run: async (client: Client, interaction: MessageContextMenuCommandInteraction) => {
        const mainMessage = interaction.targetMessage;

        mainMessage.reply(`
            Snail walks into a bar and orders a drink, bartender says “we dont serve your kind” and throws him out the door.
            Two weeks later the same snail comes back and says to the bartender “what the hell was that for?”`);
        }
};
```
**Result:**  
![https://i.imgur.com/VMmEyKx.png](https://i.imgur.com/VMmEyKx.png)
![https://i.imgur.com/XaDykG6.png](https://i.imgur.com/XaDykG6.png)
```
