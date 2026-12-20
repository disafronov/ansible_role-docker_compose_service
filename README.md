# ansible_role-docker_compose_service

Manage Docker Compose projects through systemd. Requires a non-empty `compose`
definition for every service. Optional `files` are written relative to the
service working directory.

```yaml
docker_compose_service:
  example:
    compose: |
      services:
        web:
          image: nginx:alpine
    files:
      .env:
        content: |
          TZ=Asia/Yerevan
      config/settings.yaml:
        content: |
          example: true
        owner: root
        group: root
        mode: "0644"
```

The role writes the Compose definition to
`/opt/docker-compose_<name>/compose.yaml` with `root:root` and mode `0644`.
Additional files default to `root:root` and mode `0600`; `content` is
required. Nested directories are created automatically.

Additional file paths must be relative, cannot contain `.` or `..` path
components, and cannot replace Compose's standard root configuration names:
`compose.yaml`, `compose.yml`, `docker-compose.yaml`, or
`docker-compose.yml`. Additional files are copied from their declared content. Use Ansible lookups if file content comes from another inventory file.

Changing the unit, Compose definition, or any additional file triggers a
restart of the affected systemd service. The unit executes `docker compose
up --remove-orphans --force-recreate -d` and `docker compose down`.
Existing files on disk are not automatically deleted.

**Breaking change:** the former `env` parameter is no longer supported.
Describe `.env` under `files` when needed. The role no longer passes
`--env-file .env` explicitly; Docker Compose uses its usual environment-file
discovery rules.
