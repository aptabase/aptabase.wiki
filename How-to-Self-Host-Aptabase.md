### Requirements
- [Docker](https://www.docker.com/) (or another OCI container runtime);
- [Postgres](https://www.postgresql.org/) for transactional store;
- [Tinybird](https://www.tinybird.co/) for analytics store;

The docker image is built on every commit to main and published to GitHub Packages.

You can run the container with:

```sh
docker run \
  -e BASE_URL=http://localhost:3000 \
  -e DATABASE_URL=... \
  -p 3000:80 \
  ghcr.io/aptabase/aptabase:main
```

The command above will start aptabase in a container and expose it via port 3000.

- All environment variables are documented on the [EnvSettings.cs](https://github.com/aptabase/aptabase/blob/main/src/Application/EnvSettings.cs) file.
- The container listens on PORT 80 by default.