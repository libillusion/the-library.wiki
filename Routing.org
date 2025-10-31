## Defining Routes

Routes is defined in illusion.server as so:
```
illusion.server \   # continues function call in a newline
    --[method]="[path]->[function]"
```

For an example, when I access / from a browser (GET), I want "index" to execute.

```sh
function index() {
    # anything in stdout (output) is your return data
    cat << EOF
<!DOCTYPE html>
<head><title>My website!</title></head>
<body><h1>Hi Visitors!</h1></body>
EOF
    @respond 200
    return
}

# calls the server
illusion.server \
    --get="/->index"

# ... or a bit more advanced and systematic
illusion.routes.add "/" "index" "GET"
illusion.server # the route is already added
```