# Deploy with "screen"

(Source: https://unix.stackexchange.com/questions/362115/how-to-keep-a-python-script-running-when-i-close-putty)

The `screen` tool, available for all Linux distros, supports running apps in background session.

To install it, run `apt-get install screen`.

To use:
`$ screen`

A new shell is started. In this shell, you can start your Python script. Then you can press _Ctrl+Shift+A_ then _D_. It will detach your terminal from the shell that is running your script. Furthermore, the script is still running in it.

To see how your script is running, you can call `screen -r`. This will reattach your terminal to the shell with the Python script you left running in background.


# Misc.

List running services: `ps -aux`

Kill service: `kill [id]`