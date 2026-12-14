FROM node:24.24.0-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

FROM node:24.24.0-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY src ./src
COPY package*.json ./
# The image's unprivileged user: the app only reads its files and listens on 4000.
USER node
EXPOSE 4000
# The API server. The same image runs the Twitter syncs (node src/scripts/syncTwitterHistory.js,
# node src/scripts/syncTwitterResearchTrends.js) as one-shot jobs.
CMD ["node", "src/index.js"]
