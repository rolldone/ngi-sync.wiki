# Base information
ngi-sync is to help sync code to the server continuously

### What is this tool made for?
My experience: \
This really helps me when working in wsl and docker environment. With the tight ram limitations I should be able to
work productively. Using vscode remotely to the docker container will eat up ram on the wsl. Because the vscode core
will move to wsl in full, and here it is the problem. I made this tool so that my environment remains on windows host and me
just sync my code to docker with ssh.
