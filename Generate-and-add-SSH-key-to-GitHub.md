### Generate a new SSH key with a custom name (use `-f` to set the filename)
```bash
ssh-keygen -t ed25519 -C "yevhen.ovsii@raiffeisen.ua" -f ~/.ssh/id_ed25519_personal
```
This creates:

- Private key: `~/.ssh/id_ed25519_personal`
- Public key: `~/.ssh/id_ed25519_personal.pub`

### Add the key to the agent (macOS)
```bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_personal
```

### Set a host _alias_ in `~/.ssh/config` to use this key (handy for multiple accounts)
```bash
vi .ssh/config 
```
```
...

Host github-personal
  HostName ssh.github.com
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes
  AddKeysToAgent yes
  Port 443
  User git
```

### Add the public key to GitHub
```bash
pbcopy < ~/.ssh/id_ed25519_personal.pub   
# GitHub → Settings → SSH and GPG keys → New SSH key → paste
```

### Test and use

```bash
ssh -T git@github-personal
```

***

https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent