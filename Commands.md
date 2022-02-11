Xor commands are called this way:

```text
<prefix><command_name_or_alias> [...arguments]
[input]
```

The `<prefix>` should be either `\` or `>`.

> Note that you cannot use custom prefixes as for now.
>
> Also, the current two prefixes have their special meanings which will be clarified below.

Here’s an example of a simple command call:

```text
\ping
```

Or one with arguments:

```text
>sh curl ifconfig.me
```