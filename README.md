# What this is

This is a collection of various configs that I have set up.

I use these configs on several different computers and would get frustrated whenever I had to wipe a computer and would have to redo all my configs by hand.

Now that problem is no more!

## Setup

Clone this repo, `cd` into it, and run `setup.sh`

### Git local config (required)

`.gitconfig` includes `~/.gitconfig.local`. The git email is not in this repo. Create this file on each computer:

```sh
git config --file ~/.gitconfig.local user.email "you@example.com"
```

Or create it by hand:

```ini
[user]
    email = you@example.com
```

## Teardown

`cd` into this directory, and run `teardown.sh`
