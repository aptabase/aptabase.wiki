### Requirements
- [Docker](https://www.docker.com/) (or another OCI container runtime);
- [Postgres](https://www.postgresql.org/) for transactional store;
- [Tinybird](https://www.tinybird.co/) for analytics store;

The docker image is built on every commit to main and published to GitHub Packages.

You can pull it with:

```sh
docker pull ghcr.io/aptabase/aptabase:main
```

- All environment variables are documented on the [EnvSettings.cs](https://github.com/aptabase/aptabase/blob/main/src/Application/EnvSettings.cs) file.
- The container listens on PORT 80 by default.