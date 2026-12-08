ARG SOURCEIMAGE
FROM ${SOURCEIMAGE}
ARG USERID

USER root

RUN set -ex; \
    microdnf -y upgrade --disableplugin=subscription-manager; \
    microdnf clean all --disableplugin=subscription-manager; \
    rm -rf /var/cache/yum; 

USER $USERID