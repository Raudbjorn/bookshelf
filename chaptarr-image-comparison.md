# Chaptarr Docker Image Size Analysis

**Date**: 2025-11-11
**Comparison**: beta (411MB) vs latest (1.21GB)

---

## Size Difference

| Image | Size | Created | Ratio |
|-------|------|---------|-------|
| **beta** | 411MB | July 6, 2025 | Baseline |
| **latest** | 1.21GB | October 1, 2025 | **2.95x larger** |

**Absolute Difference**: +800MB

---

## Root Causes of Bloat

### 1. Multi-Architecture Support (~270MB)

**Latest image** includes binaries for THREE architectures in a single image:

```dockerfile
COPY /app/linux-x64 /tmp/linux-x64       # 90.2MB
COPY /app/linux-arm64 /tmp/linux-arm64   # 90.4MB
COPY /app/linux-arm /tmp/linux-arm       # 89.3MB
```

Then uses build-time platform detection to copy the right one to `/app/`:

```dockerfile
RUN case "$TARGETPLATFORM" in
    "linux/amd64") ARCH_DIR="linux-x64" ;;
    "linux/arm64") ARCH_DIR="linux-arm64" ;;
    "linux/arm/v7") ARCH_DIR="linux-arm" ;;
esac &&
cp -r /tmp/${ARCH_DIR}/* /app/ &&
rm -rf /tmp/linux-*
```

**Problem**: The `rm -rf /tmp/linux-*` doesn't reduce image size because Docker layers are immutable. All 3 architecture binaries remain in the layer where they were COPYed.

**Impact**: +270MB of unnecessary binaries for unused architectures

---

### 2. FFmpeg and Multimedia Tools (~556MB layer)

**Latest** installs extensive multimedia processing tools:

```dockerfile
RUN apt-get update && apt-get install -y \
    # ... base dependencies ...
    ffmpeg \              # ~400MB with dependencies
    php-cli \             # ~50MB
    php-mbstring \
    php-xml \
    php-json \
    wget \
    gosu
```

**Beta** only installs minimal dependencies:

```dockerfile
RUN apt-get update && apt-get install -y \
    libicu67 libssl1.1 libgssapi-krb5-2 zlib1g \
    libstdc++6 libgcc-s1 \
    sqlite3 libsqlite3-0
```

**Impact**: +510MB for multimedia processing capability

---

### 3. m4b-tool for Audiobook Processing (~2.8MB)

```dockerfile
RUN wget https://github.com/sandreas/m4b-tool/releases/download/v.0.4.2/m4b-tool.phar \
    -O /usr/local/bin/m4b-tool && \
    chmod +x /usr/local/bin/m4b-tool && \
    php /usr/local/bin/m4b-tool --version
```

**Purpose**: Audiobook chapter splitting, merging, and metadata manipulation.

**Impact**: +2.8MB (negligible, but requires PHP runtime)

---

### 4. Enhanced Entrypoint Script

**Latest** adds sophisticated user/permission management:

```dockerfile
COPY docker-entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

Features:
- PUID/PGID environment variable support
- Safe ownership changes
- gosu for privilege dropping
- Read-only volume handling

**Beta** uses simple USER directive:

```dockerfile
USER abc
```

**Impact**: +3.5KB (negligible, but adds gosu dependency)

---

## Layer Breakdown

### Beta Image (411MB Total)

```
80.7MB   Debian base (bullseye)
70.7MB   .NET Runtime 6.0.36
20.3MB   ASP.NET Core 6.0.36
36.2MB   Base system libraries
46MB     Minimal dependencies (sqlite3, libicu, etc.)
78.3MB   Chaptarr application files
78.3MB   Permission setup (chown layer)
---
411MB    Total
```

### Latest Image (1.21GB Total)

```
Base layers (same as beta):         ~226MB
Multi-arch binaries (all 3):        ~270MB
FFmpeg + multimedia layer:          ~556MB
m4b-tool:                            ~2.8MB
Application (linux-x64):            ~90MB
Application install layer:          ~84MB
---
1.21GB   Total
```

---

## Why These Changes Were Made

### Audiobook Focus

The **latest** image shifted toward audiobook processing with:
- **FFmpeg**: Convert audiobook formats (M4A, M4B, MP3)
- **m4b-tool**: Chapter management, metadata embedding
- **PHP**: Runtime for m4b-tool

This aligns with Chaptarr's audiobook-first mission.

### Multi-Architecture Support

Supporting ARM devices (Raspberry Pi, NAS devices) requires ARM binaries, but the implementation is inefficient:
- **Current**: Single fat image with all architectures
- **Better**: Separate images per architecture (Docker manifest list)

### User Permission Flexibility

PUID/PGID support is standard in LinuxServer.io images and allows running as any user, fixing permission issues with mounted volumes.

---

## Optimization Recommendations

### 1. Multi-Stage Build with Manifest List (**Save ~540MB**)

Instead of one fat image:

```dockerfile
# Build separate images per architecture
FROM --platform=linux/amd64 ...
# Only copy linux-x64 binaries

FROM --platform=linux/arm64 ...
# Only copy linux-arm64 binaries

FROM --platform=linux/arm/v7 ...
# Only copy linux-arm binaries
```

Then create manifest list:

```bash
docker manifest create robertlordhood/chaptarr:latest \
  robertlordhood/chaptarr:latest-amd64 \
  robertlordhood/chaptarr:latest-arm64 \
  robertlordhood/chaptarr:latest-arm
```

Docker automatically pulls the correct architecture.

**Result**: Each platform-specific image would be ~411-500MB instead of 1.21GB.

---

### 2. Optional Audiobook Tools Layer (**Save ~560MB for non-audiobook users**)

Create two variants:

**chaptarr:latest-minimal** (No FFmpeg, ~650MB):
- For users who don't process audiobooks
- Just book metadata and library management

**chaptarr:latest** (Full, 1.21GB):
- With FFmpeg and m4b-tool
- For audiobook users

Or use runtime detection:

```dockerfile
# Install FFmpeg only if ENABLE_AUDIOBOOK_PROCESSING=true
RUN if [ "$ENABLE_AUDIOBOOK_PROCESSING" = "true" ]; then \
      apt-get install -y ffmpeg php-cli; \
    fi
```

---

### 3. Use Alpine Linux Base (**Save ~200MB**)

Alpine base images are much smaller:

```
Debian Bullseye base: ~80MB
Alpine Linux base:     ~5MB
```

**Trade-offs**:
- musl libc instead of glibc (potential compatibility issues)
- Smaller package ecosystem
- Different package manager (apk vs apt)

**Estimated Final Size**: ~600-700MB with FFmpeg, ~300MB without

---

### 4. Minimize Layer Duplication

Current issue:

```dockerfile
COPY /app/linux-x64 /tmp/linux-x64       # 90.2MB added to layer
COPY /app/linux-arm64 /tmp/linux-arm64   # 90.4MB added to layer
COPY /app/linux-arm /tmp/linux-arm       # 89.3MB added to layer
RUN cp -r /tmp/linux-x64/* /app/         # 90.2MB DUPLICATED
RUN rm -rf /tmp/linux-*                  # Doesn't reduce size!
```

**Fix**: Copy directly to final location in multi-stage build.

---

## Recommended Image Strategy for Bookshelf

Based on this analysis, here's what I recommend for Bookshelf:

### Option A: Minimal + Optional Audiobook (Recommended)

**bookshelf:latest** (~400-500MB):
- .NET 8 runtime
- Minimal dependencies
- SQLite
- No FFmpeg by default

**bookshelf:audiobook** (~900MB-1GB):
- All of bookshelf:latest
- FFmpeg
- Optional audiobook tools

### Option B: Modular Runtime Dependencies

```dockerfile
# Install FFmpeg only if mounted volume contains audiobook files
RUN if [ -f "/config/enable-audiobook-processing" ]; then \
      apt-get install -y ffmpeg; \
    fi
```

### Option C: Builder Pattern

```dockerfile
# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
# Build Bookshelf

# Stage 2: Runtime minimal
FROM mcr.microsoft.com/dotnet/aspnet:8.0-bookworm-slim AS runtime-minimal
# Copy only app

# Stage 3: Runtime full
FROM runtime-minimal AS runtime-full
RUN apt-get install -y ffmpeg
```

Then:
- `docker build --target runtime-minimal -t bookshelf:latest`
- `docker build --target runtime-full -t bookshelf:audiobook`

---

## Conclusions

1. **Multi-arch fat images are inefficient** - Use manifest lists instead
2. **FFmpeg is 50% of the bloat** - Make it optional or separate image
3. **Beta image size (411MB) is reasonable** - Latest grew 3x unnecessarily
4. **Bookshelf should learn from beta**, not latest - Keep images lean

---

## Action Items for Bookshelf

- [ ] Design multi-stage Dockerfile with minimal base
- [ ] Create manifest list for multi-architecture support
- [ ] Offer minimal and full variants
- [ ] Document image size in README
- [ ] Set up automated builds per architecture
- [ ] Consider distroless or Alpine base for production

---

**Document End**
