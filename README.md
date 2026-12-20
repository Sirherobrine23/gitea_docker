# Custom docker image

This gitea build have base to run gitea, bases is `debian:sid`, installed software:

- Git
- Gnupg
- Gitea

## Patch validation

The root Gitea patches track upstream `main`. The `28` series retains the
28.x releases' issue context menu API; the main series uses the newer
`ConvContentType` and `ConvContentItem` arguments and the shared reaction
template/picker. Live snapshots supply the same allowed reactions as the normal
issue view and include reaction counts in their resume state. The `28.3`,
`28.4`, and `28.5` series use the upstream permission-aware comment filtering
service; older 28.x releases retain their original helper. The main series uses the
upstream `PullMergeBox` refresh method for live merge state updates.

Build tools use the official Go 1.27.2 and Node 24 images on Debian Bookworm.
This avoids linking the build's Node.js to libraries in Debian sid transitions.

Runner sources come from the upstream `https://gitea.com/gitea/runner.git`
repository, with the custom runner options patch applied during the build.
The Gitea image also includes this runner. Set the `RUNNER_REPO` and
`RUNNER_TAG` build arguments to select another repository or ref.

`patches/apply.sh` applies patches in version order and stops on the first
failure. For a release, an exact major/minor directory takes precedence over
a major directory, followed by the root series. For example, `v1.27.2` selects
`patches/gitea/1.27/`, while `v28.1.0` and `v28.2.0` share `patches/gitea/28/`.

For example, with an unmodified Gitea checkout at `/tmp/gitea`:

```sh
sh patches/apply.sh /tmp/gitea "$PWD/patches/gitea" main
```

The `Validate patched sources` workflow builds the patched runner, Gitea main,
and the latest stable Gitea release, including the live update tests. Pushes to
`main` rebuild both image workflows; manual Gitea runs also force a rebuild even
when the upstream version is already published.

## Run

Docker:

```sh
docker run --restart on-failure --pull always -d -v gitea_data:/data -p 3000:3000 ghcr.io/sirherobrine23/gitea:latest
```

Docker compose:

```yml
name: "Gitea server"

volumes:
  # SSL Certs
  ssl:
    labels: [ "ssl", "certs" ]
  # Data to storage all gitea data, includes config and repositorys
  gitdata:
  dbdata:

# make default network communication
#
# CIDR to IPv4: 10.4.0.0/24
# CIDR to IPv6: fd0f:df83:64a7::/48
#
# Gitea:    10.4.0.2, fd0f:df83:64a7::0002
# Postgres: 10.4.0.3, fd0f:df83:64a7::0003
# Redis:    10.4.0.4, fd0f:df83:64a7::0004
networks:
  sh23_services:
    name: sh23_services
    enable_ipv6: true
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.4.0.0/24
          gateway: 10.4.0.1
        - subnet: fd0f:df83:64a7::/48
          gateway: fd0f:df83:64a7::0001

services:
  # Build gitea image and deploy config
  gitea:
    container_name: gitea
    restart: "always"
    image: ghcr.io/sirherobrine23/gitea:latest
    pull_policy: always
    depends_on:
      - db
    env_file:
      - .env
    environment:
      GITEA__database__USER: ${DB_USER}
      GITEA__database__PASSWD: ${DB_PASS}
      GITEA__mailer__ENABLED: "false"
      GITEA__email_0x2E_incoming__ENABLED: "false"
      GITEA__service__REGISTER_EMAIL_CONFIRM: "false"
    networks:
      sh23_services:
        ipv4_address: 10.4.0.2
        ipv6_address: fd0f:df83:64a7::0002
    ports:
      - 22:22/tcp   # git ssh
      - 80:80/tcp   # HTTP
      - 443:443/tcp # HTTPs
    volumes:
      - ssl:/ssl:ro             # SSL Certs read only
      - gitdata:/data:rw        # Storage all data here
      - ./app.ini:/data/app.ini # Config

  # postgres DB server
  db:
    image: postgres:17
    restart: always
    volumes:
      - dbdata:/var/lib/postgresql/data
    env_file:
      - .env
    environment:
      POSTGRES_PASSWORD: ${DB_PASS}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_DB: ${DB_NAME}
    networks:
      sh23_services:
        ipv4_address: 10.4.0.3
        ipv6_address: fd0f:df83:64a7::0003
        aliases:
          - postgres

  # Gitea runner
  runner:
    restart: "always"
    image: ghcr.io/sirherobrine23/act_runner:latest
    pull_policy: always
    depends_on: [gitea]
    environment:
      GITEA_RUNNER_REGISTRATION_TOKEN: ${GITEA_RUNNER_TOKEN}
      GITEA_INSTANCE_URL: http://gitea:3000
    env_file:
      - .env
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:rw
    networks:
      sh23_services:
        ipv4_address: 10.4.0.5
        ipv6_address: fd0f:df83:64a7::0005
```
