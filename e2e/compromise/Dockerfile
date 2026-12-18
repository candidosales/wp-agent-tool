# Build context: repo root. Driven by e2e/compromise.sh.
FROM rust:1-alpine AS build
RUN apk add --no-cache musl-dev
WORKDIR /src
COPY Cargo.toml Cargo.lock ./
COPY src src
# Cache mounts keep crates and incremental output across builds (shared by all e2e images).
# touch: a reused COPY layer can carry old mtimes, which cargo would treat as up to date.
RUN --mount=type=cache,target=/usr/local/cargo/registry \
	--mount=type=cache,target=/src/target \
	find src -exec touch {} + && cargo build --release && cp target/release/wp-agent /usr/local/bin/wp-agent

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends procps gcc libc6-dev && rm -rf /var/lib/apt/lists/*
COPY --from=build /usr/local/bin/wp-agent /usr/local/bin/wp-agent
COPY e2e/compromise/rk_hook.c e2e/compromise/scenario.sh /e2e/
# Byte-for-byte copy of the index.php WPForms writes to uploads/wpforms/cache.
COPY e2e/compromise/wpforms-index.php /var/www/html/wp-content/uploads/wpforms/cache/index.php
# Stub wp-cli (every call fails fast) and a minimal WordPress tree; only the
# Compromise module's result matters here.
RUN printf '#!/bin/sh\nexit 1\n' > /usr/local/bin/wp && chmod +x /usr/local/bin/wp \
 && mkdir -p /var/www/html/wp-content/uploads/2024/01 \
 && echo '<?php' > /var/www/html/wp-config.php \
 && echo '<?php // Silence is golden.' > /var/www/html/wp-content/uploads/index.php \
 && printf '<?php\n/* Silence is golden */\n?>\n' > /var/www/html/wp-content/uploads/2024/index.php
