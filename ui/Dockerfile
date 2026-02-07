ARG NODE_VERSION=22.0.0

FROM node:${NODE_VERSION}-alpine AS build

WORKDIR /app

RUN --mount=type=bind,source=package.json,target=package.json \
    --mount=type=bind,source=package-lock.json,target=package-lock.json \
    --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

    
COPY package*.json ./
RUN npm ci
    
COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev"]