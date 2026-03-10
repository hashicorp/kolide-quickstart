# Copyright IBM Corp. 2017, 2018
# SPDX-License-Identifier: MIT

FROM alpine:3.4
MAINTAINER Kolide Developers <engineering@kolide.co>

RUN apk update && apk add openssl && apk add curl && rm -rf /var/cache/apk/*

ENTRYPOINT ["openssl"]
