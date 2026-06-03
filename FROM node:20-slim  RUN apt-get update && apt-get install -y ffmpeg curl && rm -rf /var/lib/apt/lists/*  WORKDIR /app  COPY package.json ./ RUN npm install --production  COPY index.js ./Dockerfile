FROM node:20-slim

RUN apt-get update && apt-get install -y ffmpeg curl && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY package.json ./
RUN npm install --production

ARG CACHEBUST=1
COPY index.js ./

EXPOSE 8080

CMD ["node", "index.js"]
