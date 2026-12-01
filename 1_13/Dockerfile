# FROM ubuntu:24.04
FROM golang:1.27

RUN apt update
RUN apt install -y curl

RUN rm -rf /usr/local/go
# https://go.dev/doc/install
RUN curl -sL https://go.dev/dl/go1.16.15.linux-amd64.tar.gz | tar -C /usr/local -xzf -
ENV PATH="/usr/local/go/bin:${PATH}"

WORKDIR /usr/src/app

COPY . .
RUN go build

EXPOSE 8080
CMD [ "./server" ]
