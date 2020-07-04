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

## Properties

### `name`
The command's name.

### `description`
The command's description. This will be shown in the `help` command's embed description.

### `permissions`
An array containing the command's permissions. This is an array of [`PermissionResolvables`](https://discord.js.org/#/docs/main/stable/typedef/PresenceResolvable), so these can be strings, numbers, or, as seen above, enum values from `Permissions.FLAGS` -- which is the preferred method.

## Methods

### `run`
The function that is called to run the command, which is run every time a user calls the command in Discord.

It takes a message and an array of strings as its arguments.

### `init`
The function that is called when the command is registered. This function is entirely optional, and in most cases, unnecessary. But it can be run to perform set-up tasks for the command, such as checking prerequisites & warning the user of any missing functionality.

It takes no arguments, and returns nothing.

## Registration

Commands will not be automatically detected by the core registry. You need to include them in the `registerCommands` function in `src/index.ts`.

```ts
cardinal.registry.registerCommands(TestCommand, HelpCommand, KickCommand, ...);
```