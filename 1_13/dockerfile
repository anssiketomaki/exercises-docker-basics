# FROM ubuntu:24.04
FROM golang:1.27

EXPOSE 8080

RUN apt update
RUN apt install -y curl

RUN rm -rf /usr/local/go
# https://go.dev/doc/install
# locally working image
# RUN curl -sL https://go.dev/dl/go1.16.15.linux-arm64.tar.gz | tar -C /usr/local -xzf -
# this works too with "--platform linux/amd64" in docker build 
RUN curl -sL https://go.dev/dl/go1.16.15.linux-amd64.tar.gz | tar -C /usr/local -xzf -
ENV PATH="/usr/local/go/bin:${PATH}"

WORKDIR /usr/src/app
# COPY go.mod go.sum ./
# RUN go mod download


COPY . .
RUN go build
# RUN go build -v -o /usr/local/bin/app ./...

CMD [ "./server" ]
