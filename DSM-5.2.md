I'm targeting my Synology NAS as the backup host. Out of the box it runs an `rsync` daemon, or at least when you enable backup services it does. See: https://www.synology.com/en-global/knowledgebase/tutorials/613. 

I can make everything work with one master account on the NAS that handles all the backups. The backup has to be run by root on the backup client, in order to copy everyone's files (unless you were only doing backups of your own home drive).

Since it's one account on the server side, there's basically no security across the different machines. Anyone can read anyone else's backup. For me at home that's not a problem.

I tried adding to `/etc/rsyncd.conf`, and restarted with `restart rsyncd-adapter` and it took my changes. I fear I may have broken the TimeMachine backup, which I don't want to do. 

The `rsync` startup scripts are a bit cryptic, and start an `rsync` that's in `/usr/syno/bin/`. I don't see how their default `rsync` service gets its configuration file, unless they've recompiled with different defaults. [But I really should investigate further. I haven't thoroughly traced the start-up script.]

I believe the owner and permissions on my NetBackup directory were messed up. Certainly the owner, which I reset to `chown root:root /volume1/NetBackup`. The permissions are 000, which is strange but works (I guess if you use root to access it, at least).