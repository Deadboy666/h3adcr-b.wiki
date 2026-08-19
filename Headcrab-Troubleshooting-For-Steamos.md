if you see this 

(1)deck@steamdeck

do this
```
kate ~/.bashrc
```
replace this line 
```
[[ $- != *i* ]] && return
```
with this
```
[[ $- != *i* ]] && return || true
```
then save file and reopen Konsole.

Konsole will show this instead.

deck@steamdeck
