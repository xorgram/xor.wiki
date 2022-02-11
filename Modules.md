## Installing a module

Reply the module file with the following command:

```text
\install
```

> **⚠️ Disclaimer**
>
> Modules you install can have full control of your account.
> Please be sure that you are installing modules from a trusted source, like [@xormod](https://t.me/xormod).
>
> In case if something wrong happens, the Xor authors will not be responsible for your carelessness.

## List all modules

```text
\modules
```

## Disabling modules

```text
\disable mod1 mod2 mod3
```

## Enabling modules

```text
\enable mod1 mod2 mod3
```

## Uninstalling modules

```text
\uninstall mod1 mod2 mod3
```

## Writing modules

A Xor module is [a set of message handlers and a unique name](https://github.com/xorgram/xor/blob/main/src/module.ts#L3). Any developer can write them easily.

Here’s a simple example:

```ts
import { Module, CommandHandler } from '@xorgram/xor';

export default <Module> {
  name: 'hello',
  handlers: new CommandHandler(
    'hello',
    async (_client, event) => {
      await event.message.reply({ message: 'Hello you!' })
    }
  )
}
```

> Note that the above example is in TypeScript, it should get built to CJS before it can be used.

For more information on handlers and types, please refer to the source code for now.