FROM python:3.12-slim-bookworm
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PYTHONUNBUFFERED=1

RUN apt-get update && apt-get install -y --no-install-recommends \
      xvfb x11vnc novnc websockify jq tzdata fonts-liberation ca-certificates openssl \
    && rm -rf /var/lib/apt/lists/* \
    && ln -sf vnc.html /usr/share/novnc/index.html

# The real browser the tracker drives over CDP: Google Chrome on amd64, Debian's Chromium on arm64
# (Google ships no Linux ARM build of Chrome).
ARG TARGETARCH
RUN apt-get update \
    && if [ "$TARGETARCH" = "amd64" ]; then \
         python3 -c "import urllib.request as u; u.urlretrieve('https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb', '/tmp/chrome.deb')" \
         && apt-get install -y --no-install-recommends /tmp/chrome.deb; \
       else \
         apt-get install -y --no-install-recommends chromium; \
       fi \
    && rm -rf /var/lib/apt/lists/* /tmp/*

COPY requirements.txt /tmp/requirements.txt
# Patchright (patched Playwright), plus its Chromium as a fallback if the system browser fails to start.
RUN pip install -r /tmp/requirements.txt \
    && patchright install --with-deps chromium \
    && rm -rf /var/lib/apt/lists/* /tmp/*

# The map library (Leaflet) ships in www/, served by the add-on itself (cached on the phone).
COPY rootfs/app /app
COPY run.sh /
RUN chmod +x /run.sh

# Last, so a version bump doesn't invalidate the cached Chromium/apt layers above.
ARG BUILD_VERSION=dev
ENV FT_VERSION=${BUILD_VERSION}

CMD ["/run.sh"]
