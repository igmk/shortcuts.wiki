## Scope
Shortcut for creating a ssh tunnel with

`ssh -X -N -L localhost:<PORT>:localhost:<PORT> <USER>@<HOST>.meteo.uni-koeln.de`

was useful for tunneling jupyter notebooks, now deprecated by [jupyter-igmk](https://github.com/igmk/shortcuts/wiki/jupyter-igmk)

## Dependencies
openssh-client

## Usage
`tunnel4jpy <port> <user>@<host>`

if the <user> on your local machine is the same as the user at the IGMK network you can make it even shorter

`tunnel4jpy <port> <host>`

