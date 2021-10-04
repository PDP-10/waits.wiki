- Go to http://sky-visions.com/dec/waits/
- Download the SYS00x disk images, SYSTEM files, and .ini files.
- Clone https://github.com/rcornwell/sims/
- Make pdp10-ka.
- Unzip the SYS00x disk images.
- Run `pdp10-ka waits.ini` or `pdp10-ka wabbn.ini`.
- Type `go 200` to start system.
- Type `LOGIN 1,REG` to log in.

Note, the COMCSS[S,SYS] file is damaged and needs to be restored from tape to build the monitor.