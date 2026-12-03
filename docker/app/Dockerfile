# syntax=docker/dockerfile:1

# Node.js version maintenance
# - The dependency and build stages run on the Node 26 image for Debian 13
#   (trixie), with the minor and patch version left floating.
# - The exact Node.js version is pinned in three places that must stay in
#   sync: `.nvmrc`, `engines.node` and `devEngines.runtime` in package.json.
#   pnpm downloads that version during `pnpm install` and runs every script
#   with it, so the image's own Node only starts pnpm.
# - The runtime stage is distroless Node 26 on Debian 13: no shell, no package
#   manager, and it runs as the `nonroot` user (uid 65532).
ARG BUILD_IMAGE=node:26-trixie-slim
ARG RUNTIME_IMAGE=gcr.io/distroless/nodejs26-debian13:nonroot

# ============================================
# Stage 1: Dependencies Installation Stage
# ============================================

FROM ${BUILD_IMAGE} AS dependencies

# Set working directory
WORKDIR /app

# Copy package-related files first to leverage Docker's caching mechanism
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./

# Strip the "version" field so that version-only bumps don't bust the layer cache
RUN node -e "const p=require('./package.json');delete p.version;require('fs').writeFileSync('./package.json',JSON.stringify(p,null,2))"

# Node >=25 no longer ships corepack, so install the pnpm version pinned in
# package.json's `packageManager` field (the single source of truth) with npm.
# The build stage re-runs this helper, because it starts from the bare base
# image.
COPY --chmod=755 <<'EOF' /usr/local/bin/install-pnpm
#!/bin/sh
set -e
v=$(node -p "require('/app/package.json').packageManager.split('@')[1].split('+')[0]")
npm install -g --no-audit --no-fund "pnpm@${v}"
EOF

# Install project dependencies with frozen lockfile for reproducible builds.
# This also downloads the Node.js runtime pinned in `devEngines.runtime`.
RUN --mount=type=cache,target=/root/.npm \
    --mount=type=cache,target=/root/.local/share/pnpm/store \
  install-pnpm && pnpm install --frozen-lockfile

# ============================================
# Stage 2: Build Next.js application in standalone mode
# ============================================

FROM ${BUILD_IMAGE} AS builder

# Set working directory
WORKDIR /app

# Copy project dependencies from dependencies stage
COPY --from=dependencies /app/node_modules ./node_modules
COPY --from=dependencies /usr/local/bin/install-pnpm /usr/local/bin/install-pnpm

# Copy application source code
COPY . .

ENV NODE_ENV=production

# Next.js collects completely anonymous telemetry data about general usage.
# Learn more here: https://nextjs.org/telemetry
ENV NEXT_TELEMETRY_DISABLED=1

# Build Next.js application
# The cache mount has its own `id`: a mount without one is keyed by its target
# path alone, and the build server builds every app there, so they all shared
# one Turbopack cache and `next build` could hang on another app's cache.
# A cache mount also keeps .next/cache out of the image, so cached fetch
# responses from the build are not available at runtime.
RUN --mount=type=cache,target=/root/.npm \
    --mount=type=cache,id=coordinate-distance-next-cache,target=/app/.next/cache \
  install-pnpm && pnpm build

# The runtime image has no shell, so the writable cache directory for the
# prerender cache and the image optimizer is created here and copied over.
RUN mkdir -p /runtime-cache/images

# ============================================
# Stage 3: Run Next.js application
# ============================================

FROM ${RUNTIME_IMAGE} AS runner

# Set working directory
WORKDIR /app

ENV NODE_ENV=production

# Next.js standalone server.js reads HOSTNAME to decide which interface to bind.
# Without this, it binds to the container hostname (e.g. 718b6faa03a6) and
# health checks to 127.0.0.1 get ECONNREFUSED.
ENV HOSTNAME="0.0.0.0"
ENV PORT=3000

# Next.js collects completely anonymous telemetry data about general usage.
# Learn more here: https://nextjs.org/telemetry
ENV NEXT_TELEMETRY_DISABLED=1

# Copy production assets
COPY --from=builder --chown=65532:65532 /app/public ./public

# Automatically leverage output traces to reduce image size
# https://nextjs.org/docs/advanced-features/output-file-tracing
COPY --from=builder --chown=65532:65532 /app/.next/standalone ./
COPY --from=builder --chown=65532:65532 /app/.next/static ./.next/static

# Writable directory for the prerender cache and the image optimizer cache
COPY --from=builder --chown=65532:65532 /runtime-cache ./.next/cache

# Expose port 3000 to allow HTTP traffic
EXPOSE 3000

# Exec form: the image has no shell, curl or wget, so the check is a Node
# one-liner run with the image's own binary.
HEALTHCHECK --start-period=10s --interval=5s --timeout=5s --retries=3 \
  CMD ["/nodejs/bin/node", "-e", "fetch('http://127.0.0.1:' + (process.env.PORT || 3000) + '/').then(r => process.exit(r.ok ? 0 : 1), () => process.exit(1))"]

# Start Next.js standalone server (the image's entrypoint is the Node binary)
CMD ["server.js"]
