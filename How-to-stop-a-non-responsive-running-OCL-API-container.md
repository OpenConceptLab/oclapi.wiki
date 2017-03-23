Go to `oclapi/django-nonrel/ocl` and run `docker-compose down` command. If it didn't work, use these steps.

1. Run `docker ps` to find the container ID.
2. To terminate the container, use the following command:

```
docker rm -fv CONTAINER_ID
```

The `-f` flag is short for `--force=false`, which forces the removal of a running container. The `-v` flag is short for `--volumes=false`, which removes the volumes associated with the container. You can use the long or short version of the flags.