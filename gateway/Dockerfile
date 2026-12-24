FROM alpine:3.25
RUN apk add --no-cache squid
COPY squid.conf /etc/squid/squid.conf
# Start as squid so logs to the container's stdout stay writable (no root-to-squid privilege drop)
USER squid
EXPOSE 3128
CMD ["squid", "-N", "-f", "/etc/squid/squid.conf"]
