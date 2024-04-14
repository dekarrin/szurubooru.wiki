# Are you trying to mount a directory onto a file (or vice-versa)?

`docker-compose up` produces an error similar to this:

```
Cannot start service server: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: error mounting "/home/dekarrin/projects/szurubooru/server/config.yaml" to rootfs at "/opt/app/config.yaml": mount /home/dekarrin/projects/szurubooru/server/config.yaml:/opt/app/config.yaml (via /proc/self/fd/6), flags: 0x5000: not a directory: unknown: Are you trying to mount a directory onto a file (or vice-versa)? Check if the specified host path exists and is the expected type
```

Can result if the docker container was started when config.yaml didn't exist on the host machine. This causes mounting to create a new dir instead of mounting a file directly. To solve this, erase the prior volume and attempt to restart it.

Still looking into how to 'erase'; docker info is horribly reticent on this. Unfortunately most cases are the user genuinely doing something else like mounting a file when the dir is already in the container somehow. Trying an image rebuild.