(1)deck@steamdeck
```
kate ~/.bashrc
```
replace this line 
```
[[ $- != *i* ]] && return
```
with this
```
if [[ $- != *i* ]]; then 
    return
fi
```
then save file and reopen Konsole.