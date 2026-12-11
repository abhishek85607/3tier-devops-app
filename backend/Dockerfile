FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev


FROM node:20-alpine 
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY server.js ./
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser 
EXPOSE 5000
CMD ["node","server.js"]
LABEL org.opencontainers.image.source="https://github.com/abhishek85607/3tier-devops-app"
