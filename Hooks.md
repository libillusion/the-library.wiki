## What are hooks?

Hooks are essentially functions that runs before **OR** after the server processes an action.

**ONLY ONE** function is allowed per hook.

Those are defined by functions, and it will automatically get imported into the worker.

For example, I want this to run when the server initializes

```sh
# ./src/main.sh
source /path/to/lib.sh
# This will automatically be imported!
function illusion.server.init() {
        # blah blah blah
        database.initialize.something
}

# calls the server
illusion.server
```

## Using hooks in plugins

To use them in plugins, just define functions **WITH** your plugin's function prefix.

It will run before/alongside other hooks, such as user-defined and other plugin's hooks.

For example, let's say I wanna hook into `worker.hooks.handle_call`.

```sh
# ./plugins/test.plugin.sh
declare -A ILLUSION_PLUGIN=(
  [name]="example plugin"
  [version]="0.1"
  [description]="an example license"
  [license]="Proprietary"
  [git]="None"
  [functions_prefix]="example" # IMPORTANT!
  [variables_prefix]="EXAMPLE"
)

# This function will be AUTOMATICALLY registered.
function example.worker.hooks.handle_call() {
  echo "This will append before the main body!"
}
```

## Illusion hooks

These are the hooks that runs when Illusion initializes the web server.

- `illusion.server.init`: Runs **before** the webserver exposes a port (after arguments has been processed)

## Worker hooks

These are the hooks that runs when the server processes requests.

- `worker.hooks.handle_call`: When the server processes a request, this will run before the requested function runs.
- `worker.hooks.handle_response`: After the requested function runs, this will run before building a response.

### Addtional worker hook functions

These are the QoL functions that ease up hook handling.

You can also use the functions described in the `routes` section.

- `@set_cookie <cookie_name> <cookie_data>`
- `@set_header <header_name> <header_value>`
- `@respond <status_code> [content-type] [data]`: Data can either be passed through a pipe or use the [data] field (third argument)
- `@resolve_request` or `@resolve`: Runs the requested function and responds.

#### Accessing data

- `req.response.get`: Outputs request response to stdout.
- `req.response.get_to <variable>`: same thing, for variables instead of stdout.
- `req.data.get <json_field1> <json_field2> <...>`: Get JSON data from request (only for POST, PATCH, PUT).

- `req.data.get_to <variable> <json_field1> <json...>`: Get the data in a variable.

#### Modifying data
- `req.response.set.from_text <text>` or `req.response.set.from_args <text>`: Sets response to `<text>`.
- `req.response.set.from_stdin` or `req.response.set.from_pipe`: Sets response from piped input. 