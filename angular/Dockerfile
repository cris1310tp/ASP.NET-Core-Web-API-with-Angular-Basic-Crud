# Etapa 1: Construcción de Angular
FROM node:14-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install --legacy-peer-deps || npm install
COPY . .
RUN npx ng build --prod

# Etapa 2: Servidor Nginx
FROM nginx:alpine
COPY --from=builder /app/dist/angular /usr/share/nginx/html
RUN printf 'server {\n listen 80;\n location / {\n  root /usr/share/nginx/html;\n  index index.html;\n  try_files $uri $uri/ /index.html;\n }\n}\n' > /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
