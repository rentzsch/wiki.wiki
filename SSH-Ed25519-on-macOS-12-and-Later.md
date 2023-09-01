Create a new Ed25519 Keypair
----------------------------

```sh
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Use macOS Keychain to Store your Keypair's Password
---------------------------------------------------

```sh
nano ~/.ssh/config
```

Enter the following text:

```
Host *
  UseKeychain yes
```

Upload Public Key
-----------------

```sh
cat ~/.ssh/id_ed25519.pub | pbcopy
ssh user@example.com
nano ~/.ssh/authorized_keys
```

Use it!
-------

```sh
ssh user@example.com
```

References
----------

<https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#about-ssh-key-passphrases>