FROM ubuntu:24.04

RUN apt update
RUN apt install -y curl

# -fsSL: fail cleanly on http errors, silent, Show errors, -L follows redirects
# "bash -" throws command on newline in relation to fetched stuff
RUN curl -fsSL https://deb.nodesource.com/setup_16.x | bash -
RUN apt-get install -y nodejs

# set workdir and copy project to container
WORKDIR /usr/src/app
COPY . .


# see versions, debug
RUN node -v && npm -v

# actually build project
RUN npm install
RUN npm run build
RUN npm install -g serve

CMD [ "serve", "-s", "-l", "5001", "build" ]
