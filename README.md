# Bash Alises

## Install

Append a source ~/.aliases line to your .zshrc (only if it’s not already there).

```bash
curl -fsSL https://raw.githubusercontent.com/vgerya/bash_aliases/master/.aliases -o ~/.aliases && grep -qxF 'source ~/.aliases' ~/.zshrc || echo 'source ~/.aliases' >> ~/.zshrc
```

then 
```bash
source ~/.zshrc
```

1. quietly downloads the file and saves it to your home directory.
2. checks whether the sourcing line already exists.
3. adds the sourcing line only if it wasn’t found.
