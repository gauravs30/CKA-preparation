FROM node:26-alpine

WORKDIR /app

# Install Yarn globally via npm
RUN npm install -g yarn

COPY . .

RUN yarn install --production

CMD ["node", "src/index.js"]

EXPOSE 3000
 