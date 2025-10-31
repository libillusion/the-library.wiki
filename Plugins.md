## Importing plugins
To use plugins, simply include `--plugin <file>` argument in your server initializaiton:

```sh
illusion.server \
    --plugin /path/to/plugin.sh
```

Please note that there will be a **WARNING** that you can ignore, please run it bare so you can get more insights.

The warning is going to **block** your program execution flow, so make sure to execute it once to find out ;)

## Plugins API

### Defining a plugin

To define a plugin, create an associative array with the name `ILLUSION_PLUGIN` in your file with these fields:

```sh
declare -A ILLUSION_PLUGIN=(
  [name]="cool name"
  [version]="0.1"
  [description]="an example license"
  [license]="Proprietary"
  [git]="None"
  # or [git]="https://github.com/libillusion/the-library"
  [functions_prefix]="example"
  [variables_prefix]="EXAMPLE"
)
```

### Prefixes and exports

To optimize memory usage, only certain functions and variables will get exported into the "worker".

With `function_prefix` being `example`, here are the functions that are getting exported:

- `example.functiona` ✅
- `example.functiona.b.c` ✅
- `Example.comproject` ❌
- `exampleproject` ❌
- `example` ❌

And with `variables_prefix` being `EXAMPLE`, here are also the variables that are exported:

- `EXAMPLE` ✅
- `EXAMPLE_DOG_APPLICATION` ✅
- `EXAMPLEPROJECT` ✅
- `exAMplEProJect` ❌
- `_EXAMPLEPROJECT` ❌

### Defining hooks

Hooks now will be embedded with the function prefix. For example, if I want to create a hook for `worker.hooks.handle_call` with `function_prefix` being `example`:

```sh
# This will automatically gets added!
function example.worker.hooks.handle_call() {
    @log "$REQ_PEERADDR"
}
```

It works the same way for all other hooks.