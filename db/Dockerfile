FROM mysql:8.0

LABEL maintainer="databridge-instructor" \
      service="database" \
      description="MySQL Database customized with Auto-Initialization"

ENV MYSQL_ROOT_PASSWORD=root \
    MYSQL_DATABASE=appdb

VOLUME ["/var/lib/mysql"]

COPY init.sql /docker-entrypoint-initdb.d/

HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 \
    CMD mysqladmin ping -h localhost -u root -p${MYSQL_ROOT_PASSWORD} || exit 1