# --- Build stage: export the Expo web app as static assets ---
FROM node:20-alpine AS build

WORKDIR /app

# Install dependencies first for better layer caching.
COPY package.json package-lock.json ./
RUN npm ci

# Copy the app source.
COPY . .

# EXPO_PUBLIC_* values are inlined at build time by Expo.
# Pass the backend URL that will be reachable from the user's browser.
ARG EXPO_PUBLIC_AGENT_API_URL=http://localhost:8000
ENV EXPO_PUBLIC_AGENT_API_URL=${EXPO_PUBLIC_AGENT_API_URL}

# Export a static web build to /app/dist.
RUN npx expo export --platform web

# --- Runtime stage: serve the static bundle with nginx ---
FROM nginx:1.27-alpine

# SPA routing: serve index.html for client-side routes.
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
