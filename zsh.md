
### Add a new directory in your Dropbox (or use an existing one)
mkdir -p ~/Dropbox/ohmyzsh

### move existing file to Dropbox
`mv ~/.zshrc ~/Dropbox/ohmyzsh/zshrc`

### symlink file back to your local directory
`ln -s ~/Dropbox/ohmyzsh/zshrc ~/.zshrc`