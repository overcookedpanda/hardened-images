# Hardened Apache Airflow 2.x
#
# The official `slim` image with its attack surface cut down and its packages
# patched on every build. Nothing in it is specific to one deployment: no DAGs,
# no connections, no extra drivers. Add yours in a derived image (see README).
#
# Why not a Docker Hardened Image: DHI ships Airflow 3 only, and Airflow 3
# changes the DAG and REST APIs, so moving to it is a migration rather than a
# base swap. This hardens the official 2.x image instead.
#
# Why `slim`: the full image preinstalls ~80 providers and a Java/Docker/uv
# toolchain, which carry most of its fixable CRITICAL findings. Add only the
# providers you use.
FROM apache/airflow:slim-2.11.2-python3.11

LABEL org.opencontainers.image.title="hardened-airflow" \
      org.opencontainers.image.description="Apache Airflow 2.x slim, patched on every build, no sudo, docker CLI, uv or setuid binaries, Postgres and StatsD support" \
      org.opencontainers.image.source="https://github.com/overcookedpanda/hardened-images" \
      org.opencontainers.image.licenses="Apache-2.0"

USER root

# Debian packages.
#
# * The SQL Server ODBC driver (msodbcsql18) and its Microsoft apt repo go:
#   upgrading that package needs Microsoft's EULA accepted, so a patched build
#   can't keep it. Add it back in a derived image if you use SQL Server.
# * The docker CLI (docker-ce-cli, a static Go binary with its own CVEs) and
#   its apt repo go: a task that needs Docker should use the Docker provider
#   against a daemon socket, not a CLI baked into every Airflow process.
# * sudo goes: the airflow user isn't a sudoer, so it is only a setuid binary.
#   Its prerm refuses removal while root has no password unless
#   SUDO_FORCE_REMOVE=yes is set.
# * full-upgrade, not upgrade: plain `upgrade` holds back a fix that changes
#   dependencies, and the base layer lags Debian's security updates.
# * `--error-on=any`: by default a repository that fails to download is only a
#   warning, and the build quietly upgrades nothing from it.
# * ca-certificates first: the base image's CA bundle can't verify the
#   MariaDB repository's mirror, so the strict update needs the current bundle
#   from Debian before it can read that repository.
#
# The base image's SHELL sets pipefail, so `|| true` keeps "nothing matched"
# from failing the build.
RUN { dpkg-query -W -f '${Package}\n' 'msodbcsql*' 'mssql-tools*' docker-ce-cli sudo 2>/dev/null || true; } \
        | SUDO_FORCE_REMOVE=yes xargs -r apt-get purge -y && \
    { grep -rlZ -e packages.microsoft.com -e download.docker.com /etc/apt/sources.list.d/ 2>/dev/null || true; } \
        | xargs -0 -r rm -f && \
    rm -f /etc/apt/keyrings/docker.asc && \
    apt-get update && \
    apt-get install -y --only-upgrade ca-certificates && \
    apt-get update --error-on=any && \
    apt-get full-upgrade -y && \
    apt-get autoremove -y --purge && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/*

# No setuid or setgid binaries (su, mount, passwd, ksu, ssh-keysign, ...).
# Nothing in a container needs to gain privileges, and the image runs with
# no-new-privileges just as well.
RUN find / -xdev -perm /6000 -type f -exec chmod a-s {} + && \
    ! find / -xdev -perm /6000 -type f | grep -q .

USER airflow

# Postgres for the metadata database (the slim image has no psycopg2) and
# StatsD for metrics. Pinned to Airflow's constraints for this release, so the
# build can't quietly move Airflow or its dependencies.
RUN PY="$(python -c 'import sys; print("%d.%d" % sys.version_info[:2])')" && \
    curl -fsSL --retry 3 -o /tmp/constraints-upstream.txt \
        "https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PY}.txt" && \
    pip install --no-cache-dir \
        "apache-airflow[statsd,postgres]==${AIRFLOW_VERSION}" \
        --constraint /tmp/constraints-upstream.txt

# Security pins above the constraints, each for a fixable CRITICAL the
# constraint pin would otherwise keep. Exact versions so the build is
# reproducible; each must stay at or above its floor:
#   PyJWT   >= 2.14.0      auth bypass, CVE-2026-102268
#   anyio   >= 4.14.2      TLS spoofing, CVE-2026-63374
#   certifi >= 2026.10.18  compromised emSign root, GHSA-6q48-6c7w-9gw2
# All are minor or patch moves inside the ranges Airflow and FAB declare;
# `pip check` fails the build if one stops being compatible.
RUN pip install --no-cache-dir \
        "PyJWT==2.15.1" "anyio==4.16.0" "certifi==2026.11.20" && \
    pip check

# CVE-2026-59243 (FAB provider, Azure AD OAuth): the FAB auth manager decodes
# the Azure ID token without checking its signature unless the login config
# sets verify_signature, so a forged token can log in as any user. The fix,
# FAB provider 3.7.3, flips that default to True, but 3.x needs Airflow 3, so
# this applies the same one-line change to the 1.x provider in the image. An
# explicit verify_signature in webserver_config.py still wins either way.
# The build fails if the line isn't there to change, so a provider bump can't
# drop the fix silently. Trivy still matches the provider by version, hence
# the entry in .trivyignore.
RUN f="$(python -c 'from importlib.metadata import files; print(next(str(p.locate()) for p in files("apache-airflow-providers-fab") if str(p).endswith("security_manager/override.py")))')" && \
    grep -q 'client_kwargs.get("verify_signature", False)' "$f" && \
    sed -i 's/client_kwargs.get("verify_signature", False)/client_kwargs.get("verify_signature", True)/' "$f" && \
    ! grep -q 'client_kwargs.get("verify_signature", False)' "$f" && \
    python -m compileall -q "$f"

# uv ships with the base only to speed up its own build; Airflow falls back to
# pip and virtualenv without it. Uninstalled rather than deleted so no
# dist-info is left for scanners, and its bundled CA store
# (GHSA-hq85-5cpj-mr62) goes with it.
#
# The Kubernetes provider must stay out: while it is installed, `import
# airflow` loads the whole kubernetes client, and every Airflow process (each
# running task has two) pays roughly 90 MB of memory for it. The slim image
# doesn't have it; the check fails the build if an extra pulls it back in.
RUN pip uninstall -y uv && \
    pip check && \
    ! python -c "import airflow.providers.cncf.kubernetes" 2>/dev/null

# Constraints for derived images: Airflow's file with every installed package
# pinned to the version in this image. Installing with the upstream file
# instead would downgrade the security pins above.
COPY merge-constraints.py /tmp/merge-constraints.py
RUN python /tmp/merge-constraints.py /tmp/constraints-upstream.txt > /tmp/constraints.txt

USER root
RUN install -D -m 0644 -o root -g root /tmp/constraints.txt /opt/hardened-airflow/constraints.txt && \
    rm -f /tmp/constraints.txt /tmp/constraints-upstream.txt /tmp/merge-constraints.py
USER airflow

# Gunicorn gives its webserver workers 5 s to exit after SIGTERM, not 30 s.
# Gunicorn 25 added a control socket served by a thread in the master, and the
# webserver preloads the Flask app in that master before forking workers. On
# the arm64 runner a worker now and then logs "Worker exiting" on SIGTERM and
# never exits, and the master waits for it for its default 30 s graceful
# timeout, well past `docker stop`'s 10 s and close to Kubernetes' 30 s.
# * --no-control-socket: Airflow doesn't use the socket (it manages workers
#   with signals), so the master stays single-threaded when it forks.
# * --graceful-timeout 5: however a worker gets stuck, the master SIGKILLs
#   it after a 5 s grace period, reaps it and exits on its own, well inside
#   docker stop's 10 s, instead of being killed itself. The 5 s bounds the
#   wait for workers; killing, reaping and the master's exit add a little.
# Command-line flags win over this variable, and setting it replaces it.
ENV GUNICORN_CMD_ARGS="--no-control-socket --graceful-timeout 5"

WORKDIR /opt/airflow
