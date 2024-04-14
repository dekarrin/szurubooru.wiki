# Difficulties and Debugging

There is not much in the official docs so doc'ing getting this to run in a dev environemnt (vs code) on linux.

# Are you trying to mount a directory onto a file (or vice-versa)?

`docker-compose up` produces an error similar to this:

```
Cannot start service server: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: error mounting "/home/dekarrin/projects/szurubooru/server/config.yaml" to rootfs at "/opt/app/config.yaml": mount /home/dekarrin/projects/szurubooru/server/config.yaml:/opt/app/config.yaml (via /proc/self/fd/6), flags: 0x5000: not a directory: unknown: Are you trying to mount a directory onto a file (or vice-versa)? Check if the specified host path exists and is the expected type
```

Can result from a sequence of steps:
 * The docker container was started when server/config.yaml didn't exist on the host machine via `docker-compose up`; this will cause a new *directory* to be put in its place.
* Somehow, this can get 'stuck' in docker-compose. Possibly bc a rebuild causes the dir to be loaded in to the image itself; more debugging would be needed to verify this. This is what results in the error.

## Solution:

Force a rebuild using `docker build --no-cache` of the image. Then start as normal.

# Dockerfile caching re-arranging

Some re-arranging of the Dockerfile for server is needed to prevent it from continually rebuilding deps and taking a long time and having gigs and gigs of intermediate images.

Just move the copy step down a little bit.

# Permission denied: '/data/temporary-uploads'

Above error can occur in logs when you get an Internal Server Error while uploading an image. This indicates that the mount point is not writable by the docker command. In my case, docker command runs as my user, `dekarrin`, via assigning myself to the `docker` system group. So, I needed to go in and chown the MOUNT_DIR to myself: `chown dekarrin:dekarrin /var/local/szurubooru/data`.