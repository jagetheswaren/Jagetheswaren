
# Normal docker instruction file : 
# # 1. Select Node.js environment
# FROM node:22-alpine

# # 2. Set working directory
# WORKDIR /app

# # 3. Copy package files
# COPY package*.json ./

# # 4. Installs the dependencies listed in package-lock.json.
# RUN npm ci

# # 5. Copy application source code
# COPY . .

# # 6. Document application port
# EXPOSE 5000

# # 7. Start application
# CMD ["node", "server.js"]


#Build the Docker image
#docker build -t pulseworks-app .

#Check the image
#docker images

#Run the container
#docker run -d --name pulseworks-api -p 5000:5000 pulseworks-app

#Test the application
#docker ps



#Multi-stage Dockerfile builds
# ==================================
# STAGE 1: INSTALL DEPENDENCIES
# ==================================

FROM node:22-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev


# ==================================
# STAGE 2: PRODUCTION APPLICATION
# ==================================

FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

# Copy dependencies from Stage 1
COPY --from=dependencies /app/node_modules ./node_modules

# Copy application configuration
COPY package*.json ./

# Copy application source code
COPY server.js ./

EXPOSE 5000

CMD ["node", "server.js"]





#Download the image : 
#docker pull company/pulseworks-api:latest

#Run the application : 
#docker run -d -p 5000:5000 company/pulseworks-api:latest

#You build one image
#docker build -t pulseworks-app .

#Multiple containers
#docker run -d --name api1 -p 5001:5000 pulseworks-app
#docker run -d --name api2 -p 5002:5000 pulseworks-app
#docker run -d --name api3 -p 5003:5000 pulseworks-app


#Stop the previous container
#docker stop pulseworks-api

#Remove the previous container
#docker rm pulseworks-api



#Code for changing user
# # ==================================
# # STAGE 1: DEPENDENCIES
# # ==================================

# FROM node:22-alpine AS dependencies

# WORKDIR /app

# COPY package*.json ./

# RUN npm ci --omit=dev


# # ==================================
# # STAGE 2: PRODUCTION
# # ==================================

# FROM node:22-alpine AS production

# WORKDIR /app

# ENV NODE_ENV=production

# COPY --from=dependencies /app/node_modules ./node_modules

# COPY package*.json ./
# COPY server.js ./

# # Run application as non-root user
# USER node

# EXPOSE 5000

# CMD ["node", "server.js"]



#docker exec pulseworks-api whoami

# Can you change the name?
# Yes! You can create your own Linux user

# FROM node:22-alpine

# WORKDIR /app

# RUN adduser -D pulseuser

# USER pulseuser

# COPY package*.json ./

# CMD ["node", "server.js"]



#So if i have multiple containers like node code , mongodb code
#if we dont want to start them seperately i can start it by running one file

#What is Docker Compose?
#Docker Compose allows us to define multiple services in one file
#and start them together.


#Create docker-compose.yml