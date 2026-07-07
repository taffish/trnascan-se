FROM debian:12-slim AS builder

ARG TRNASCAN_SE_VERSION=2.0.13
ARG TRNASCAN_SE_SOURCE_SHA256=895a02a59257bdabbb62753b59ee46c9760e6ce4ca864f2b161b2602992d5168
ARG INFERNAL_VERSION=1.1.5
ARG INFERNAL_SOURCE_SHA256=ad4ddae02f924ca7c85bc8c4a79c9f875af8df96aeb726702fa985cbe752497f
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            curl \
            make \
            perl; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "http://eddylab.org/software/infernal/infernal-${INFERNAL_VERSION}.tar.gz" \
      -o infernal.tar.gz; \
    echo "${INFERNAL_SOURCE_SHA256}  infernal.tar.gz" | sha256sum -c -; \
    mkdir infernal; \
    tar -xzf infernal.tar.gz -C infernal --strip-components=1; \
    cd infernal; \
    ./configure --prefix=/opt/infernal; \
    build_jobs="$(nproc)"; \
    if [ "${build_jobs}" -gt 2 ]; then build_jobs=2; fi; \
    make -j"${build_jobs}"; \
    make install; \
    /opt/infernal/bin/cmsearch -h 2>&1 | grep -F "INFERNAL ${INFERNAL_VERSION}" >/dev/null; \
    /opt/infernal/bin/cmscan -h 2>&1 | grep -F "INFERNAL ${INFERNAL_VERSION}" >/dev/null; \
    /opt/infernal/bin/cmalign -h 2>&1 | grep -F "INFERNAL ${INFERNAL_VERSION}" >/dev/null

WORKDIR /tmp/build/trnascan-se

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/UCSC-LoweLab/tRNAscan-SE/archive/refs/tags/v${TRNASCAN_SE_VERSION}.tar.gz" \
      -o trnascan-se.tar.gz; \
    echo "${TRNASCAN_SE_SOURCE_SHA256}  trnascan-se.tar.gz" | sha256sum -c -; \
    tar -xzf trnascan-se.tar.gz --strip-components=1; \
    mkdir -p bin; \
    ./configure --prefix=/opt/trnascan-se; \
    build_jobs="$(nproc)"; \
    if [ "${build_jobs}" -gt 2 ]; then build_jobs=2; fi; \
    make -j"${build_jobs}"; \
    make install; \
    mkdir -p \
      /opt/trnascan-se/share/doc/tRNAscan-SE \
      /opt/trnascan-se/share/licenses/tRNAscan-SE; \
    cp -a README INSTALL change_log.txt Demo /opt/trnascan-se/share/doc/tRNAscan-SE/; \
    install -m 0644 LICENSE /opt/trnascan-se/share/licenses/tRNAscan-SE/LICENSE; \
    install -m 0644 COPYING /opt/trnascan-se/share/licenses/tRNAscan-SE/COPYING; \
    /opt/trnascan-se/bin/tRNAscan-SE -h 2>&1 | grep -F "tRNAscan-SE ${TRNASCAN_SE_VERSION}" >/dev/null

FROM debian:12-slim

ARG TRNASCAN_SE_VERSION=2.0.13
ARG INFERNAL_VERSION=1.1.5
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            gzip \
            hostname \
            perl \
            procps; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/trnascan-se /opt/trnascan-se
COPY --from=builder /opt/infernal /opt/infernal

ENV PATH=/opt/trnascan-se/bin:/opt/infernal/bin:${PATH}
ENV TRNASCAN_SE_HOME=/opt/trnascan-se
ENV INFERNAL_HOME=/opt/infernal

RUN set -eux; \
    for exe in \
        cmalign \
        cmbuild \
        cmcalibrate \
        cmconvert \
        cmemit \
        cmfetch \
        cmpress \
        cmscan \
        cmsearch \
        cmstat; do \
      ln -sf "/opt/infernal/bin/${exe}" "/opt/trnascan-se/bin/${exe}"; \
    done; \
    for exe in \
        tRNAscan-SE \
        EukHighConfidenceFilter \
        MitoHighConfidenceFilter \
        fasta2gsi \
        sstofa \
        eufindtRNA \
        trnascan-1.4 \
        covels-SE \
        coves-SE \
        cmsearch \
        cmscan \
        cmalign \
        perl \
        hostname \
        ps; do \
      command -v "$exe" >/dev/null; \
    done; \
    tRNAscan-SE -h 2>&1 | grep -F "tRNAscan-SE ${TRNASCAN_SE_VERSION}" >/dev/null; \
    cmsearch -h 2>&1 | grep -F "INFERNAL ${INFERNAL_VERSION}" >/dev/null; \
    cmscan -h 2>&1 | grep -F "INFERNAL ${INFERNAL_VERSION}" >/dev/null; \
    cmalign -h 2>&1 | grep -F "INFERNAL ${INFERNAL_VERSION}" >/dev/null; \
    EukHighConfidenceFilter -h 2>&1 | grep -F "Usage: EukHighConfidenceFilter" >/dev/null; \
    MitoHighConfidenceFilter -h 2>&1 | grep -F "Usage: MitoHighConfidenceFilter" >/dev/null; \
    ldd "$(command -v eufindtRNA)" > /tmp/eufindtRNA.ldd; \
    ! grep -F "not found" /tmp/eufindtRNA.ldd >/dev/null; \
    ldd "$(command -v trnascan-1.4)" > /tmp/trnascan-1.4.ldd; \
    ! grep -F "not found" /tmp/trnascan-1.4.ldd >/dev/null; \
    ldd "$(command -v covels-SE)" > /tmp/covels-SE.ldd; \
    ! grep -F "not found" /tmp/covels-SE.ldd >/dev/null; \
    ldd "$(command -v coves-SE)" > /tmp/coves-SE.ldd; \
    ! grep -F "not found" /tmp/coves-SE.ldd >/dev/null; \
    ldd "$(command -v cmsearch)" > /tmp/cmsearch.ldd; \
    ! grep -F "not found" /tmp/cmsearch.ldd >/dev/null; \
    ldd "$(command -v cmscan)" > /tmp/cmscan.ldd; \
    ! grep -F "not found" /tmp/cmscan.ldd >/dev/null; \
    ldd "$(command -v cmalign)" > /tmp/cmalign.ldd; \
    ! grep -F "not found" /tmp/cmalign.ldd >/dev/null; \
    rm -f /tmp/eufindtRNA.ldd /tmp/trnascan-1.4.ldd /tmp/covels-SE.ldd /tmp/coves-SE.ldd /tmp/cmsearch.ldd /tmp/cmscan.ldd /tmp/cmalign.ldd

RUN set -eux; \
    mkdir -p /tmp/taf-trnascan-se-check; \
    cd /tmp/taf-trnascan-se-check; \
    cp /opt/trnascan-se/share/doc/tRNAscan-SE/Demo/Example1.fa .; \
    tRNAscan-SE \
      -q \
      -Q \
      --thread 1 \
      --detail \
      -H \
      -o result.out \
      -f result.ss \
      -s result.iso \
      -m result.stats \
      -b result.bed \
      -j result.gff \
      -a result.fa \
      Example1.fa \
      >/tmp/taf-trnascan-se-default.log 2>&1; \
    test -s result.out; \
    test -s result.ss; \
    test -s result.iso; \
    test -s result.stats; \
    test -s result.bed; \
    test -s result.gff; \
    test -s result.fa; \
    grep -F "Sequence" result.out >/dev/null; \
    grep -F "Inf" result.out >/dev/null; \
    grep -F "Seq:" result.ss >/dev/null; \
    grep -F "Str:" result.ss >/dev/null; \
    grep -F "ID=CELF22B7.trna" result.gff >/dev/null; \
    if ! EukHighConfidenceFilter \
      -i result.out \
      -s result.ss \
      -o euk-filter \
      -p euk \
      >/tmp/taf-trnascan-se-euk-filter.log 2>&1; then \
      cat /tmp/taf-trnascan-se-euk-filter.log >&2; \
      exit 1; \
    fi; \
    test -s euk-filter/euk.out; \
    test -s euk-filter/euk.ss; \
    test -s euk-filter/euk.log; \
    tRNAscan-SE \
      -q \
      -Q \
      -L \
      -o legacy.out \
      Example1.fa \
      >/tmp/taf-trnascan-se-legacy.log 2>&1; \
    test -s legacy.out; \
    grep -F "Sequence" legacy.out >/dev/null; \
    cd /; \
    rm -rf \
      /tmp/taf-trnascan-se-check \
      /tmp/taf-trnascan-se-default.log \
      /tmp/taf-trnascan-se-euk-filter.log \
      /tmp/taf-trnascan-se-legacy.log

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=trnascan-se
