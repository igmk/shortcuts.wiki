Especially those working constantly on certain HPC platforms, you know that every N weeks you need to update your ssh key pairs.

This script generates a public-private key pair (with the ed25519 protocol) with a name label and it moves the key pair to the .ssh folder where previously owned pairs with the same name are overwritten. Finally, it also prints the public part of the key so you can easily copy it for upload to the platform portal.

Here is what I do every 6 weeks on my computers

    genkey dkrz

I can provide a password, or I simply click 2 times return for a passwordless key

the program puts 2 files in .ssh named dkrz and dkrz.pub, and prints something like the following:

    The key's randomart image is:
    +--[ED25519 256]--+
    | o+.+o.          |
    | . *=. . .       |
    |  =o+.. o +      |
    | o +.. . + + .   |
    |  B.+   S o = .  |
    |.o O.. . + + o   |
    |+ + ... . E o    |
    |.o ..  . . .     |
    |. ..  o+o        |
    +----[SHA256]-----+
 
    This is your public key:
    ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFvJvEpKblVQfxwPM3NIIkbzgsIPZXetzgSFLgrWaPzI <USER>@<HOST>

then I copy the last row to the dkrz user portal and I enjoy 6 more weeks of ssh access to DKRZ HPC