# Base information
ngi-sync is to help sync code to the server continuously

### What is this tool made for?
My experience: \
This really helps me when working on host like vps, wsl and docker environment. With the tight ram limitations I should be able to
work productively. Using vscode remotely to the host target it will eat up ram on the host. Because the vscode-server
will work to host in full, and here it is the problem. I made this tool so that my environment remains on windows and me
just sync my code to host with ssh.

How about debugging?: \
Im rarely use debugging tool on vscode. Just use only console on host :)

Still connect ssh manually? hmm :( \
Actually yes. But i have create feature ssh direct connect note, for easy to connect ssh just call "ngi-sync direct" and choose where you will connect from your ssh config note.

![ngi-sync direct](https://i.ibb.co/3pB4ssG/gg.png) 

And about the step check this [link](https://github.com/rolldone/ngi-sync/wiki/2.-Setup-(Installation)). 

Because this <"For my case `typescript-javascript|PHP Intelephense` as main extensions"> my vscode linting keep still use on my local and the code after save will sync to server automatically and compiler run on server will response code change.