FROM node:22-alpine AS dependencies

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:22-alpine AS runtime

ENV NODE_ENV=production
WORKDIR /app

COPY --from=dependencies /app/node_modules ./node_modules
COPY package.json ./
COPY server.js ./
COPY backend/config ./config
COPY backend/models ./models
COPY backend/routes ./routes
COPY backend/views ./views

USER node
EXPOSE 8080
CMD ["node", "server.js"]