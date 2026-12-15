FROM node:24.24.0-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# Both are compiled into the bundle. The dashboard is internal (reached over the tailnet or an SSH tunnel), so it serves
# at the ROOT of its own origin, not under /social. The app builds its API URLs as `${VITE_API_BASE_URL}/api/...`, so the
# base is EMPTY: the browser then calls /api/... on the same host that served the page, and the nginx config below proxies
# /api/* to the backend. No host and no CORS in the bundle. (A sub-path again = set the base to that prefix and rebuild.)
ARG VITE_API_BASE_URL=
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL}
ARG BASE_PATH=/
ENV BASE_PATH=${BASE_PATH}
RUN npm run build

FROM nginx:1.30.9-alpine AS runner
COPY --from=build /app/dist /usr/share/nginx/html
# Serve the SPA at the root and proxy /api/* to ml-social-backend:4000 (same origin, no CORS). Replaces nginx's default
# server block so the frontend container is self-contained: one port serves the UI and the API.
COPY default.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
