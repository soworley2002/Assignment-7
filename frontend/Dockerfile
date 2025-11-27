# Stage 1: Build
# Stage 1: Build
FROM node:18-alpine AS build

WORKDIR /app

# Allow passing VITE_API_URL at build time so Vite can replace import.meta.env.VITE_API_URL
ARG VITE_API_URL
ENV VITE_API_URL=${VITE_API_URL}

COPY package.json package-lock.json ./
RUN npm install

COPY . .

# Build production-ready frontend (Vite will read VITE_* env vars at build time)
RUN npm run build

# Stage 2: Serve with Nginx
FROM nginx:alpine

# Copy built files from previous stage
COPY --from=build /app/dist /usr/share/nginx/html

# Expose Nginx port
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
