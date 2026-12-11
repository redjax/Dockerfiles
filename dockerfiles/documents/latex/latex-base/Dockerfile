# syntax=docker/dockerfile:1

ARG IMAGE_VERSION=dev
ARG IMAGE_CREATED
ARG IMAGE_SOURCE="local-build"

FROM texlive/texlive:latest-small@sha256:f559c052f05c9cff234f90637071197f3b8007b2c30b79ca3d2cbac5ec46361f

ARG IMAGE_VERSION
ARG IMAGE_CREATED
ARG IMAGE_SOURCE

ARG TLMGR_REPO_URL=https://tug.ctan.org/systems/texlive/tlnet

RUN tlmgr option repository "${TLMGR_REPO_URL}" \
    && tlmgr update --self \
    && tlmgr install latexmk

WORKDIR /workspace

LABEL org.opencontainers.image.title="latex-base" \
      org.opencontainers.image.base.name="texlive/texlive:latest-small" \
      org.opencontainers.image.version="${IMAGE_VERSION}" \
      org.opencontainers.image.created="${IMAGE_CREATED}" \
      org.opencontainers.image.source="${IMAGE_SOURCE}" \
      org.opencontainers.image.documentation="https://github.com/redjax/Dockerfiles/blob/main/dockerfiles/documents/latex/README.md" \
      org.opencontainers.image.description="Reusable TeX Live build environment with latexmk."

ENTRYPOINT []

CMD ["/bin/bash"]
