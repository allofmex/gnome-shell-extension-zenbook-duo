# Development

## Debugging

For logs run in terminal

```shell
# extension
journalctl -f -o cat /usr/bin/gnome-shell

#preferences
journalctl -f -o cat /usr/bin/gjs
```

To reload (all) extension press ALT+F2 and enter `restart`


## Gnome upgrade instructions
See 
[https://gjs.guide/extensions/upgrading/gnome-shell-xx.html](https://gjs.guide/extensions/upgrading/gnome-shell-51.html)
Replace `-xx.html` with target Gnome version (like `-51.html`)