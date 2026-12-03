FROM alpine:3.15

EXPOSE 8080

WORKDIR /home

RUN apk add --no-cache wget tar libc6-compat

RUN wget https://go.dev/dl/go1.16.linux-amd64.tar.gz

RUN tar -C /usr/local -xzf go1.16.linux-amd64.tar.gz

ENV PATH="/usr/local/go/bin:${PATH}"

RUN go version

WORKDIR /app

COPY . .

RUN go build

CMD ["./server"]

