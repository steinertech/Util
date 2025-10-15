# GitHub

## Repo
Clone repo and push
```
git clone https://github.com/steinertech/Util.git
git config user.name # Show local name
git config user.email # Show local mail
git config user.name "SteinerTech"
git config user.email "205841367+steinertech@users.noreply.github.com" # See also https://github.com/settings/emails
# Windows Credential Manager delete git:https://github.com
git push # Shows login window. Click token tab. See also https://github.com/settings/personal-access-tokens
```

## Access Token
* https://github.com/settings/personal-access-tokens
```
git push
fatal: Authentication failed for 'https://github.com/steinertech/Analyze.git/'
git push # Enter Token in dialog
```

## GitHub Pages
* https://github.com/steinertech/Analyze/settings/secrets/actions For GitHub Pages PAT. Enter **PAGES_PAT** here.

## CodeSpaces
* https://github.com/settings/billing/usage
* https://github.com/steinertech/Analyze/settings/codespaces
