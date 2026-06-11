FROM node:22
WORKDIR /api
COPY . /api
RUN apt update -y
RUN npm install
RUN npm uninstall prisma @prisma/client
RUN npm install prisma@5.22.0 @prisma/client@5.22.0
RUN npx prisma generate
RUN npx prisma db push
RUN npm run build
CMD ["node", "build/index.js"]

