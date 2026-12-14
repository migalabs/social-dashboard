FROM node:24.24.0-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# Both are compiled into the bundle. The defaults serve the dashboard under /social on whatever host serves the page:
# the API base is a path, not a URL, so the browser calls /social/api/... on that same host (the proxy sends /social/api/*
# to the backend). Moving the dashboard to another host needs no rebuild; another path does (both values change).
ARG VITE_API_BASE_URL=/social
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL}
ARG BASE_PATH=/social/
ENV BASE_PATH=${BASE_PATH}
RUN npm run build

FROM nginx:1.30.9-alpine AS runner
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
