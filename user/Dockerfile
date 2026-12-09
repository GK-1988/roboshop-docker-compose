FROM node:24.23.0
EXPOSE 8080
#creates/app dir and switch to /app directory
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
CMD ["node", "server.js"]