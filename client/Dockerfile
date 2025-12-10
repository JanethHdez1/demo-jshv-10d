#ETAPA 1: CONSTRUCCIÓN DE RECURSOS

FROM node:20 AS build 

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build


#ETAPA 2: CONSTRUCCIÓN DE LA IMAGEN

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

# nginx -g daemon off;
CMD ["nginx", "-g", "daemon off;"]