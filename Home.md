GPU
`Driver Version: 396.24`

i3
```
# amixer sound control
bindsym XF86AudioRaiseVolume exec --no-startup-id amixer set Master 3%+ # raise volume
bindsym XF86AudioLowerVolume exec --no-startup-id amixer set Master 3%- # lower volume
bindsym XF86AudioMute exec --no-startup-id amixer -D pulse set Master toggle # mute

# brightness
bindsym XF86MonBrightnessUp exec xbacklight -inc 10 # increase screen brightness
bindsym XF86MonBrightnessDown exec xbacklight -dec 10 # decrease screen brightness
```