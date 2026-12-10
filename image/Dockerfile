FROM alpine:3.25 AS build

ARG FARSSH_DATE=dev
ARG FARSSH_VERSION=dev

ENV FARSSH_VERSION=${FARSSH_VERSION}
ENV FARSSH_DATE=${FARSSH_DATE}

RUN apk add --no-cache openssh
COPY sshd_farssh.conf /etc/ssh/sshd_config.d/00-farssh.conf
RUN sed -i '/^Subsystem/d' /etc/ssh/sshd_config

ADD motd /etc/motd
ADD entrypoint /farssh-entrypoint
ADD terminator /farssh-terminator

ENTRYPOINT ["/farssh-entrypoint"]
CMD ["/usr/sbin/sshd", "-e", "-D"]
