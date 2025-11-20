# 1. Указать базовый образ
FROM node:22.14.0-alpine

WORKDIR /home/app

# 2. Скопировать файл зависимостей
COPY ./package.json ./package.json
COPY ./package-lock.json ./package-lock.json

# 3. Установить зависимости
RUN npm install

# 4. Скопировать исходники
COPY . .

# 5. Запустить приложение
CMD [ "npm", "run", "dev" ]
