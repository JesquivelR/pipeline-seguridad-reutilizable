# Etapa de dependencias: solo las de produccion, desde el lockfile
FROM node:26-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# Etapa de ejecucion: usuario sin privilegios
FROM node:26-alpine
ENV NODE_ENV=production
# Se actualizan los paquetes del sistema para recibir los parches de OpenSSL y
# otras librerias de Alpine publicados despues de la imagen base.
RUN apk upgrade --no-cache
# La aplicacion no necesita npm ni yarn en ejecucion: se quitan para reducir
# la superficie de ataque y evitar CVE de las dependencias que traen incluidas.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx \
    /opt/yarn-* /usr/local/bin/yarn /usr/local/bin/yarnpkg
WORKDIR /app
COPY --from=deps --chown=10001:10001 /app/node_modules ./node_modules
COPY --chown=10001:10001 package.json ./
COPY --chown=10001:10001 src ./src
USER 10001
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s \
  CMD wget -qO- http://127.0.0.1:3000/salud || exit 1
CMD ["node", "src/servidor.js"]
