List running services: `ps -aux`
Kill service: `kill [id]`


The screen tool, available for all Linux distros, supports this.

To install it, run apt-get install screen for deb-based Linux distros, or dnf install -y screen or yum install -y screen for RPM-based ones.

To use:

$ screen

A new shell is started. In this shell, you can start your Python script. Then you can press Ctrl+Shift+A then D. It will detach your terminal from the shell that is running your script. Furthermore, the script is still running in it.

To see how your script is running, you can call screen -r. This will reattach your terminal to the shell with the Python script you left running in background.