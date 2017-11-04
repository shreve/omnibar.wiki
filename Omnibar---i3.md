Omnibar was originally designed to be an [Alfred](https://www.alfredapp.com/) replacement for Linux. The main value of Alfred is that there's a shortcut to bring up the searchbar, you perform your search, and the bar closes. This can be achieved easily using Omnibar with [i3](https://i3wm.org/).

First, enable the scratchpad by adding shortcuts to toggle it. `$mod+space` is a nice shortcut for this purpose.

```ini
# ~/.config/i3/config
bindsym $mod+space scratchpad show
bindsym $mod+Shift+space move scratchpad
```

To turn on the omnibar in the scratchpad, open a terminal, and run `omnibar`. Then press `$mod+Shift+space` to move that terminal into the scratchpad. Now press `$mod+space` to toggle the scratchpad window opened or closed.

The only thing missing is the auto-close after a query is performed. To add this, simply add a function to the configuration file

```ruby
# ~/.omnibar
Omnibar.configure do |omnibar|
  omnibar.events.after_perform = -> { `i3-msg scratchpad show` }
end
```

After a query is performed, the scratchpad will hide, and you can continue about your computing! :+1: 