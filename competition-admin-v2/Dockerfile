# Builds the app with Node 22 (Vite 7 and Tailwind v4 need it), then serves dist/ with Caddy (see Caddyfile) in place
# of `npx serve -s dist`: a few MB of memory in place of ~75 MB of Node.
FROM node:22-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY . .
# The API's address is baked into the bundle at build time; Railway hands the service's variables in.
ARG VITE_API_URL
RUN test -n "$VITE_API_URL" || (echo "VITE_API_URL is not set: the app would call its own address for the API" >&2; exit 1)
RUN npm run build

FROM caddy:2-alpine
COPY Caddyfile /etc/caddy/Caddyfile
COPY --from=build /app/dist /srv
