I love netevent, kudos to Mr. Bumiller.  If you need this, you really need it and I've found nothing else that compares.  However I had quite a bit of trouble getting it to start on bootup, my use case, I ALWAYS want it there, so here's what works for me and hopefully others.
I am mainly concerned with initializing on the input equipped machine (the other is a rarely rebooted server), but that requires the inputless machine to be listening, so this required 2 bash scripts, 1 on each machine.  The input equipped machine runs the script on the other machine via ssh on bootup, because when it went down, it left the listening ports on the inputless machine unusable and they must be restarted.
#### inputless machine initialization script:
```
#!/bin/bash
# /usr/local/bin/remote_input_slave_setup
# ref: https://github.com/Blub/netevent/wiki/Share-devices-over-the-net
killall -9 nc # perhaps an issue if you are using netcat for other things
nc -l -p 1955 | /home/<user>/.git/netevent/netevent -write & 
nc -l -p 1956 | /home/<user>/.git/netevent/netevent -write
```
Note that I am using netcat6, which assumes tcp unless otherwise specified, there is no "-t" option as Blub uses with his examples.
#### input equipped machine initialization script:
```
#!/bin/bash
# /usr/local/bin/remote_input_master_setup
# ref: https://github.com/Blub/netevent/wiki/Share-devices-over-the-net
killall netevent
ssh <inputless machine hostname or ip> /usr/local/bin/remote_input_slave_setup &
sleep 1
/home/<user>/.git/netevent/netevent -toggler "/run/.netevent_mouse" -read /dev/input/by-id/usb-Logitech_Optical_USB_Mouse-event-mouse | nc <inputless machine ip> 1955 &
sleep 0.3
/home/<user>/.git/netevent/netevent -toggler "/run/.netevent_kbd" -hotkey EV_KEY:<your hotkey choice> "@toggle" -ontoggle "echo \$GRAB > /run/.netevent_mouse" -read /dev/input/by-id/usb-Logitech_USB_Keyboard-event-kbd | nc <inputless machine ip> 1956 &
sleep 0.3
echo 0>/run/.netevent_mouse
echo 0>/run/.netevent_kbd
```
Obviously you will have to change the device references to match your setup.  I do recommend that you use /dev/input/by-id/<whatever> rather than /dev/input/eventxx because your machine can arbitrarily assign those event numbers, by-id is failsafe. 

On most distros /run is a tmpfs, so it's a good place for the toggler fifo.  Be aware though to use that directory the netevent executable itself must be owned by root.

This requires root ssh access to the inputless machine, which is considered insecure, so you may wish to research how to do that safely (forced-commands-only, search for allowed_commands.sh)
Finally I added this line to my /etc/local.d/my.start file, this is distro dependent so you may need to get creative with how to accomplish this on your distro (mine is Funtoo):
```
(sleep 5;/usr/local/bin/remote_input_master_setup) &
```
That's it, now on startup everything's going with no effort.  On the rare occasion that I need to restart the inputless machine I simply run /usr/local/bin/remote_input_master_setup on the input equipped machine after the server has booted.

After using netevent for a while, I found it would be handy to have a visual indicator as to state.  One of netevents great features is that it works in console as well as X and I access my remote machine in both daily.  But the input equipped machine is virtually always in X.  So xset can be used to set keyboard leds as an indicator.  Here's how to do that easily.  Change this line:
```
/home/<user>/.git/netevent/netevent -toggler "/run/.netevent_kbd" -hotkey EV_KEY:<your hotkey choice> "@toggle" -ontoggle "echo \$GRAB > /run/.netevent_mouse" -read /dev/input/by-id/usb-Logitech_USB_Keyboard-event-kbd | nc <inputless machine ip> 1956 &
```
To this:
```
/home/<user>/.git/netevent/netevent -toggler "/run/.netevent_kbd" -hotkey EV_KEY:<your hotkey choice> "@toggle" -ontoggle "echo \$GRAB > /run/.netevent_mouse;su <unprivileged user> -c '/usr/local/bin/toggle_scrolllock'" -read /dev/input/by-id/usb-Logitech_USB_Keyboard-event-kbd | nc <inputless machine ip> 1956 &
```
Create /usr/local/bin/toggle_scrolllock:
```
#!/bin/bash

if [[ $(cat /run/.netevent_mouse) > 0 ]]; then
	xset led named "Scroll Lock"
else
	xset -led named "Scroll Lock"
fi
```
Make it executable and owned by unprivileged user:
```
chmod 744 /usr/local/bin/toggle_scrolllock
chown <unprivileged user>: /usr/local/bin/toggle_scrolllock
```
Now the scroll lock led will tell you on which machine the keyboard/mouse is active.

Good luck!