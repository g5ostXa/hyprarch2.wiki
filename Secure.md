## UFW config

First, we need to install ufw 
```
$ sudo pacman -Syu && sudo pacman -S --noconfirm ufw
```
Then, run the following commands to add basic rules
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh (optional)
```
Finally, enable UFW
```
sudo ufw enable && sudo systemctl enable ufw.service
```