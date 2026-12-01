#multi-stage Dockerfile

FROM node:26-alpine AS installer
#using alpine img and use it at installer stage

WORKDIR /app
#initialize the app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build
#above step will create the build folder & req files

FROM nginx:latest AS deployer

COPY --from=installer /app/build /usr/share/nginx/html
