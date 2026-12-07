# dotFiles
```
git clone https://github.com/carloshdrp/dotFiles.git ~/dotFiles
```

Baixar fontes
```
brew install --cask font-jetbrains-mono-nerd-font
```

Criar pastas
```
mkdir -p ~/.config/fish ~/.config/ghostty
```

Repassar configs
```
ln -sf ~/dotFiles/config.fish   ~/.config/fish/config.fish
ln -sf ~/dotFiles/starship.toml ~/.config/starship.toml
ln -sf ~/dotFiles/Ghostty       ~/.config/ghostty/config
```

Usar o fish
```
echo /opt/homebrew/bin/fish | sudo tee -a /etc/shells
chsh -s /opt/homebrew/bin/fish
```
