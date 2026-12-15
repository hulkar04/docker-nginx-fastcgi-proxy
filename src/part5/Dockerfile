FROM debian:bookworm-slim

ENV DEBIAN_FRONTEND=noninteractive

COPY server/server.c /tmp/server.c

RUN apt-get update \
    && apt-get install -y --no-install-recommends nginx spawn-fcgi libfcgi0ldbl curl gcc libc6-dev libfcgi-dev \
    && gcc -Wall -Wextra -O2 /tmp/server.c -o /usr/local/bin/server -lfcgi \
    && apt-get purge -y --auto-remove gcc libc6-dev libfcgi-dev \
    && rm -rf /var/lib/apt/lists/* /tmp/server.c \
    && useradd --system --no-create-home appuser \
    && find / -xdev -type f -perm /6000 -exec chmod a-s {} +

COPY server/nginx/nginx.conf /etc/nginx/nginx.conf

RUN nginx -t

USER appuser
CMD ["sh", "-c", "spawn-fcgi -a 127.0.0.1 -p 8080 /usr/local/bin/server && exec nginx -g 'daemon off;'"]
