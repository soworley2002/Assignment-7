# Stage 1: build frontend
FROM node:18-alpine AS frontend-build
WORKDIR /app
COPY frontend/package.json frontend/package-lock.json ./
RUN npm ci --silent
COPY frontend/ .
RUN npm run build

# Stage 2: backend image
FROM node:lts-alpine
ENV NODE_ENV=production
WORKDIR /usr/src/app
COPY backend/package*.json ./
RUN npm ci --production --silent
COPY backend/ .

# Copy built frontend into backend public folder (if present)
COPY --from=frontend-build /app/dist ./public

EXPOSE 5000
RUN chown -R node /usr/src/app
USER node
CMD ["npm", "start"]
