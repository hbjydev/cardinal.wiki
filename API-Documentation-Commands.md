## Description

Commands are stored as classes, defined and described by their properties and methods.

## Example

```ts
import { Message, Permissions } from 'discord.js';
import Command from '../core/Command';

class TestCommand extends Command {
  public name = "test";
  public description = "A tiny lil' testing command!";
  public permissions = [ Permissions.FLAGS.SEND_MESSAGES ];

  public async run(message: Message, ...args: string[]): Promise<void> {
    await message.reply('Hi there!');
  }
}
```