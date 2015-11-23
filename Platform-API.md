# PulseAudio

All applications have PulseAudio server's socket directory mounted at `/var/run/pulse/`. This is the default socket path and programs supporting PulseAudio should work out of the box.

# Environmental variables

The following environmental variables are set within the application containers:

 - `APP_NAME` -- name of the application, as used in the application URL