ARG SOURCEIMAGE
FROM ${SOURCEIMAGE}
ARG USERID

USER root

RUN set -ex; \
    microdnf remove iptables-nft -y || true; \
    microdnf -y upgrade --disableplugin=subscription-manager; \
    microdnf -y install jq net-tools nss nss-tools procps-ng unzip rsyslog vim-minimal --disableplugin=subscription-manager; \
    microdnf clean all --disableplugin=subscription-manager; \
    rm -rf /var/cache/yum; 

USER $USERID