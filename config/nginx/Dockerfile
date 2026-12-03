FROM nginx:stable-alpine@sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3 AS runtime

# CI uses --pull and disables this stage's cache on every security-gated build.
RUN apk upgrade --no-cache && apk add --no-cache openssl
