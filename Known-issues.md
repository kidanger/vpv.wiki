## cannot open path of the current working directory: permission denied

This issue happens when opening `vpv` from a shell inside a `fuse` directory (e.g. using `sshfs`).

To fix it, edit `/etc/fuse.conf` as root and uncomment the line `user_allow_other`.
When mount a remote folder using `sshfs`, add the option `-o allow_other`.
