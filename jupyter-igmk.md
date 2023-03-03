### Scope
You are working from home and want to open a jupyter session on a machine at IGMK. Normally you should first ssh to the machine, launch a jupyter session without browser; create a ssh tunnel on a separate terminal; open a web browser and connect to jupyter through the tunnel.

... boring, better to have a program that does all of that in 1 line

### Dependencies
#### On the host machine
* ssh-server, a public IP and port 22 open. You must be able to do ssh <USER>@<HOST>.meteo.uni-koeln.de from the network your are connecting remotely
* jupyter-lab

#### On the client machine
* tmux - terminal multiplexer
* sshpass - for password management

### Usage
#### To open a session
If your username on the remote machine and the host is the same you can simply type

`jupyter-igmk open <HOST>`

if it is not (for example your user is dori at IGMK and davide on your machine) the workaround is to do

`jupyter-igmk open <USER>@<HOST>`

In principle you can have multiple sessions open (with the different hosts), but better not overdoing it.

#### To close a session
The terminal multiplexer remains active even if you close the terminal. Shutting down the PC seems an overkill. To close a specific session and liberate its resources and ports

`jupyter-igmk close <USER>@<HOST>`

To close all sessions at once

`jupyter-igmk close`



