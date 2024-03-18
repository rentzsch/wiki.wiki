```sh
# Create a `~/.deno/bin` if you don't have one already:
$ mkdir -p ~/.deno/bin

# Add it to your $PATH if it's not already there:
echo 'export PATH="$HOME/.deno/bin:$PATH"' >> $([ -w ~/.zprofile ] && echo ~/.zprofile || echo ~/.bashrc)

# Create the stub script:
cd ~/.deno/bin
touch mytool
chmod +x mytool
nano mytool
```

Fill the stub script with something like:

```sh
#!/bin/sh
exec deno run --allow-read --allow-net --no-config "$HOME/code/mytool/mytool.ts" "$@"
```