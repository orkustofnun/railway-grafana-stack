FROM nginx:alpine

# Make env var available to nginx
ENV LOKI_API_TOKEN=""

# Copy template
COPY nginx.conf /etc/nginx/nginx.conf

# At startup: read Railway's DNS server from /etc/resolv.conf (IPv6 needs
# brackets) so nginx can re-resolve Loki, substitute env vars, then run nginx
CMD DNS_RESOLVER=$(awk '/^nameserver/ {print $2; exit}' /etc/resolv.conf) \
  && case "$DNS_RESOLVER" in *:*) DNS_RESOLVER="[$DNS_RESOLVER]";; esac \
  && export DNS_RESOLVER \
  && envsubst '$LOKI_API_TOKEN $DNS_RESOLVER' \
  < /etc/nginx/nginx.conf \
  > /etc/nginx/nginx.conf.processed \
  && mv /etc/nginx/nginx.conf.processed /etc/nginx/nginx.conf \
  && nginx -g 'daemon off;'
