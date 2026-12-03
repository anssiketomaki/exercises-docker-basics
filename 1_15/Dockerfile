FROM alpine:latest

WORKDIR /app

RUN apk add --no-cache curl jq

ENTRYPOINT ["jq"]

CMD ["--version"]