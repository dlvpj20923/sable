
FROM messense/cargo-xwin@sha256:f3e680c963eff35f77908c78d97ac095d4bef1f69e4fe200447576b34cd251cb

ARG RUST_VERSION

ENV XWIN_CACHE_DIR=/opt/cargo-xwin
ENV XWIN=/opt/cargo-xwin/xwin

RUN rustup default ${RUST_VERSION} \
    && rustup component add rust-src \
    && rustup target add x86_64-pc-windows-msvc \
    && rustup target add aarch64-pc-windows-msvc \
    && cargo install --locked cargo-xwin --version 0.24.2 --force \
    && RUST_LLD="$(find "$(rustc --print sysroot)" -name rust-lld | head -n 1)" \
    && test -x "$RUST_LLD" \
    && ln -sf "$RUST_LLD" /usr/local/bin/lld-link \
    && cargo xwin cache xwin

WORKDIR /
