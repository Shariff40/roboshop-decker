FROM node:24.23.0 AS builder
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install

FROM node:24.23.0-alpine3.24
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
COPY --from=builder /app /app
EXPOSE  8080
USER roboshop
CMD ["node", "server.js"]