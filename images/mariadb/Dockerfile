# Use Ubuntu 26.04 LTS (Resolute)
FROM ubuntu:26.04

# Which MariaDB series to track, and which mirror to install it from. Any
# mirror listed at https://mariadb.org/download/ (repositories tab) works.
ARG MARIADB_SERIES=12.3
ARG MARIADB_MIRROR=https://mirrors.accretive-networks.net/mariadb/repo
# Fingerprint of the MariaDB release signing key. The key file is fetched
# over HTTPS but not pinned, so the build checks it is exactly this key.
ARG MARIADB_KEY_FINGERPRINT=177F4010FE56CA3336300305F1656F24C74CD1D8

LABEL org.opencontainers.image.title="hardened-mariadb" \
      org.opencontainers.image.description="MariaDB from the official apt repo on Ubuntu 26.04, patched on every build, non-root, setuid binaries removed" \
      org.opencontainers.image.source="https://github.com/overcookedpanda/hardened-images" \
      org.opencontainers.image.licenses="GPL-2.0-only"

# Security: Create non-root user first. Pin uid/gid 999: existing data
# volumes and tmpfs mounts (see README) are owned by 999, and a new base image
# can shift the next free system id. The build fails loudly if 999 is taken.
RUN groupadd -r -g 999 mysql && useradd -r -u 999 -g mysql mysql

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        apt-transport-https \
        ca-certificates \
        curl \
        gnupg

RUN mkdir -p /etc/apt/keyrings && \
    # Import MariaDB repository key. The key is ASCII-armored, and APT on
    # 26.04 only reads armored keys from a file ending in .asc.
    curl -fsSLo /etc/apt/keyrings/mariadb-keyring.asc 'https://mariadb.org/mariadb_release_signing_key.pgp' && \
    # Refuse the key unless it holds exactly the expected primary key.
    export GNUPGHOME="$(mktemp -d)" && \
    fprs="$(gpg --batch --show-keys --with-colons /etc/apt/keyrings/mariadb-keyring.asc \
        | awk -F: '$1=="pub"{p=1;next} p&&$1=="fpr"{print $10;p=0}')" && \
    rm -rf "$GNUPGHOME" && unset GNUPGHOME && \
    if [ "$fprs" != "$MARIADB_KEY_FINGERPRINT" ]; then \
        echo "MariaDB signing key fingerprint mismatch: got '$fprs'" >&2; exit 1; \
    fi && \
    # Add the MariaDB repository for one series. Pin a series (12.3), not a
    # rolling path: mirrors drop old rolling paths without notice, and a
    # series pin never jumps a major version on you.
    echo "# MariaDB ${MARIADB_SERIES} repository list - created $(date -u +'%Y-%m-%d %H:%M') UTC" > /etc/apt/sources.list.d/mariadb.list && \
    echo "# https://mariadb.org/download/" >> /etc/apt/sources.list.d/mariadb.list && \
    # Take the release codename from the base image so the repo always
    # matches it (installing noble packages on resolute would mismatch libs).
    . /etc/os-release && \
    echo "deb [signed-by=/etc/apt/keyrings/mariadb-keyring.asc] ${MARIADB_MIRROR}/${MARIADB_SERIES}/ubuntu ${VERSION_CODENAME} main" >> /etc/apt/sources.list.d/mariadb.list && \
    # Update package lists with new repository
    apt-get update && \
    # Security: apply available patches to the Ubuntu base packages. Without
    # this the image ships whatever versions shipped in the base layer, which
    # lag behind Ubuntu's security updates.
    #
    # full-upgrade rather than upgrade: plain `upgrade` refuses to add or remove
    # packages, so a security fix that changes dependencies is silently held
    # back. Only ~30 base packages are installed at this point (MariaDB is
    # installed below), so the removal risk full-upgrade carries is minimal.
    apt-get full-upgrade -y && \
    # Install MariaDB
    apt-get install -y --no-install-recommends \
        mariadb-server \
        mariadb-client \
        mariadb-backup \
        gosu \
        pwgen \
        tzdata

RUN echo "=== Installed MariaDB version ===" && \
    mariadb --version && \
    mariadbd --version

# The ubuntu:26.04 base ships /usr/bin/pebble, a Go service manager this
# image never runs (the entrypoint starts mariadbd directly). Drop it so its
# Go runtime can't fail the scan gate. Purge the package if dpkg owns it,
# otherwise remove the file.
RUN if [ -e /usr/bin/pebble ]; then \
        pkg="$(dpkg-query -S /usr/bin/pebble 2>/dev/null | cut -d: -f1)"; \
        if [ -n "$pkg" ]; then apt-get purge -y "$pkg" || rm -f /usr/bin/pebble; \
        else rm -f /usr/bin/pebble; fi; \
    fi && \
    test ! -e /usr/bin/pebble

RUN apt-get purge -y apt-transport-https curl gnupg && \
    apt-get autoremove -y && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/* /tmp/* /var/tmp/* && \
    rm -rf /usr/share/doc/* /usr/share/man/* /usr/share/info/*

# The mariadb-server package initialises a data directory when it installs.
# Ship /var/lib/mysql empty: otherwise the entrypoint sees an existing
# database and skips setup, so MYSQL_ROOT_PASSWORD, MYSQL_DATABASE and
# MYSQL_USER are silently ignored (and a new named volume is seeded with
# that stock database).
RUN rm -rf /var/lib/mysql && \
    mkdir -p /var/lib/mysql /var/run/mysqld /docker-entrypoint-initdb.d && \
    chown -R mysql:mysql /var/lib/mysql /var/run/mysqld && \
    chmod 1777 /tmp

# Copy custom entrypoint script
COPY docker-entrypoint.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

# Security: Remove setuid/setgid binaries to reduce attack surface
RUN find /usr/bin /usr/sbin /bin /sbin -perm /6000 -type f -delete || true

# Security: Switch to non-root user for runtime
USER mysql

# Expose port
EXPOSE 3306

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
    CMD mariadb-admin ping -h localhost --silent || exit 1

# Use custom entrypoint
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["mariadbd"]
