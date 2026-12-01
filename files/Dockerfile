FROM ubuntu:26.04

ARG DEBIAN_FRONTEND="noninteractive"
ARG SHIBD_UID="899"

RUN groupadd --system --gid "${SHIBD_UID}" _shibd && \
    useradd --system --uid "${SHIBD_UID}" --gid _shibd --home-dir /var/log/shibboleth --no-create-home --shell /usr/sbin/nologin _shibd && \
    apt-get update && \
    apt-get -y install apache2 libapache2-mod-shib supervisor && \
    a2enmod ssl rewrite proxy_http proxy_wstunnel headers && \
    a2dissite 000-default.conf && \
    apt-get -y clean

COPY ./supervisor/*.conf /etc/supervisor/conf.d/
COPY ./docker-entrypoint.sh /usr/local/bin/

RUN chmod +x /usr/local/bin/docker-entrypoint.sh

ENTRYPOINT ["docker-entrypoint.sh"]

EXPOSE 443 80

CMD ["supervisord", "-n"]
