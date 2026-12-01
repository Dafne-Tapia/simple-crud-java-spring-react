FROM node:16-alpine AS build

WORKDIR /app

ENV NODE_OPTIONS=--dns-result-order=ipv4first

COPY package.json yarn.lock ./

RUN yarn config set registry https://registry.npmjs.org

RUN yarn install --frozen-lockfile --network-timeout 600000 --network-concurrency 4

COPY . .

RUN yarn build

FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
