FROM node:24.23.0
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
ENV MONGO_URL="mongodb://mongodb:27017/users"
ENV REDIS_URL="redis://redis:6379"
CMD ["node", "server.js"]