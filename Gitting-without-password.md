### creating ssh key
#### help: [github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

```
ssh-keygen -t ed25519 -C "you@email.com"
# save as  ->  ~/.ssh/<machine_id>_git_pass  -> instead of ~/.ssh/id_ed25519
# skip (blank & enter) -- passphrase and confirm passphrase
```

### adding ssh key
#### help: [github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/<machine_id>_git_pass
```


### adding ssh key (public) to github
#### help: [github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
```
[terminal] cat ~/.ssh/<machine_id>_git_pass.pub
[github] User > Settings > SSH and GPG keys > New SSH key
# put the name of ssh (same would be helpful i.e., <machine_id>_git_pass)
# paste the output of [terminal]
# save
```

### testing ssh key
#### help: [github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)
```
ssh -T git@github.com
# for the first time put 'yes' if prompted
# for successful attempt -> 'Hi USERNAME! You've successfully authenticated, but GitHub does not'
```

### create config (without extension) file at ~/.ssh ... with
#### help: [youtube](https://youtu.be/J1BCa0N7Z7c?t=338)
```
# credential for -- git@github.com:<git_username>
Host github.com
  User git
  Hostname github.com
  #PreferredAuthentications publickey
  IdentityFile ~/.ssh/<machine_id>_git_pass
  IdentitiesOnly yes

# credential for -- git@gitlab.local:devops
Host gitlab.local
  User git
  Hostname gitlab.local
  #PreferredAuthentications publickey
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
```

### execute git commands -- clone, commit, pull, push 
```
git clone git@github.com:<git_username>/<GITHUB_REPO>.git
git add .
git config user.email "you@email.com"
git config user.name "Your Name"

git commit -m "<COMMIT MESSAGE>"
git pull
git push
```