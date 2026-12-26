FROM node:26-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.31.11-trixie-otel
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
