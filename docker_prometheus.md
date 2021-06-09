version: '2.1'

services:
 grafana:
    image: grafana/grafana:latest
    container_name: monitoring_grafana
    user: root
    # build:
    #   context: .
    #   dockerfile: prometheus.deb.Dockerfile
    # restart: unless-stopped
    # links:
    #   - prometheus:prometheus
#    volumes:
#      - ./data/grafana:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=MYPASSWORT
      - GF_USERS_ALLOW_SIGN_UP=false
      - GF_SERVER_DOMAIN=myrul.com
      - GF_SMTP_ENABLED=true
      - GF_SMTP_HOST=smtp.gmail.com:587
      - GF_SMTP_USER=myadrress@gmail.com
      - GF_SMTP_PASSWORD=mypassword
      - GF_SMTP_FROM_ADDRESS=myaddress@gmail.com

    ports:
      - "3000:3000"
    networks:
      kong-net:
        aliases:
          - "grafana.kong.com"

  prometheus-kong:
    container_name: prometheus-kong
    build:
      context: .
      dockerfile: prometheus.Dockerfile
    ports:
      - 9091:9090
    command: service prometheus start
    networks:
      kong-net:
        aliases:
          - "prometheus.kong.com"