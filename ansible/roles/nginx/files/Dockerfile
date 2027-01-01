FROM nginx:1.31.11

WORKDIR /app

COPY ./rendered/include/nginx.conf /etc/nginx/nginx.conf
COPY ./rendered/include/loki.htpasswd /etc/nginx/loki.htpasswd
RUN rm -f /etc/nginx/conf.d/default.conf

EXPOSE 80
EXPOSE 443
