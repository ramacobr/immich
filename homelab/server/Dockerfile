# Immich server oficial com os pacotes do sistema (Debian) atualizados.
# Mantenha a mesma versão do machine-learning.
FROM ghcr.io/immich-app/immich-server:v3.4.2
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
 && rm -rf /var/lib/apt/lists/*
