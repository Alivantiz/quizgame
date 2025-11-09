# --- Stage 1: build ---
FROM node:20-slim AS build

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm install

COPY . .

# 👇 получаем аргумент из docker-compose.yml
ARG VITE_API_URL=/api
# 👇 делаем доступным как переменную окружения для Vite
ENV VITE_API_URL=$VITE_API_URL

RUN npm run build

# --- Stage 2: nginx serve ---
FROM nginx:stable-alpine

RUN rm /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
