# tmux

```
ln -s ~/path/to/dir/.tmux.conf ~/.tmux.conf
```

# Install TPM
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# Install plugins with <prefix + I>

# Stupid monitor script
```
tmux new-session -d -s monitor \; source-file ./tmux/monitor.conf \; attach
```
