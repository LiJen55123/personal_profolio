# frontend/Dockerfile
FROM node:18

WORKDIR /app

# install deps first to speed up rebuilds
COPY ./package*.json ./
RUN npm install

# copy project files
COPY . .

# start the development server
#CMD ["npm", "start"]
