ARG BUILD_FROM

# Build noah-mqtt from the r3ddi fork at a pinned commit (adds PV1/PV2 values).
FROM golang:1.24-alpine AS builder
ARG NOAH_MQTT_REPO=https://github.com/r3ddi/noah-mqtt.git
ARG NOAH_MQTT_REF=81c8f92c86f2e647e038ce7dbea81ff215abd9a6
RUN apk add --no-cache git
WORKDIR /src
RUN git init -q . && git remote add origin "$NOAH_MQTT_REPO" \
    && git fetch -q --depth 1 origin "$NOAH_MQTT_REF" && git checkout -q FETCH_HEAD
RUN CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o /noah-mqtt ./cmd/noah-mqtt

FROM $BUILD_FROM
COPY config.json /
COPY --from=builder /noah-mqtt /noah-mqtt
COPY rootfs/docker-entrypoint.sh /
RUN chmod a+x /noah-mqtt /docker-entrypoint.sh
ENTRYPOINT [ "/docker-entrypoint.sh" ]
