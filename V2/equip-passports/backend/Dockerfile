FROM node:20-slim

# Чтобы Prisma работал
RUN apt-get update && apt-get install -y openssl && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# 1. Устанавливаем зависимости
COPY package*.json ./
RUN npm install --omit=dev

# 2. Prisma
COPY prisma ./prisma
RUN npx prisma generate

# 3. Код
COPY src ./src

ENV NODE_ENV=production
EXPOSE 8080

# Вариант: сид делать только при деплое, а не всегда
CMD ["sh", "-c", "npx prisma migrate deploy && node src/index.js"]
