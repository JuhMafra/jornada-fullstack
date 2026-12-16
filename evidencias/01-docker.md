Preparação — abrir o projeto pronto

cd ~/jornada-fullstack

ls -la

docker info

ls src/

ls test/

ls scripts/

cat package.json

ls -l package-lock.json

1. Dockerização

1.1. Criar o .dockerignore

nano .dockerignore

Conteúdo:

.git
.github
node_modules
dist
evidencias
.env
.env.*

1.2. Criar o Dockerfile

nano Dockerfile

Conteúdo:

FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY src/ ./src/
COPY scripts/ ./scripts/
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /app/dist/ /usr/share/nginx/html/
EXPOSE 80

cat Dockerfile

1.3. Construir a imagem

docker build -t jornada-fullstack:v1 .

docker images

1.4. Criar e testar o container

docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1

docker ps

docker logs jornada-web

curl -I http://localhost:18081 

http://localhost:18081 

1.5. Entender o ciclo de vida

docker stop jornada-web

docker ps -a

docker start jornada-web

curl -I http://localhost:18081 
saida:aluno@IteamMNS-S8-03:~/jornada-fullstack$ curl -I http://localhost:18081
HTTP/1.1 200 OK
Server: nginx/1.27.5
Date: Tue, 15 Dec 2026 23:55:39 GMT
Content-Type: text/html
Content-Length: 2572
Last-Modified: Tue, 15 Dec 2026 23:52:18 GMT
Connection: keep-alive
ETag: "6b21d2b2-a0c"
Accept-Ranges: bytes



---------------------------------
O Node.js foi usado primeiro porque ele é necessário para preparar o projeto e gerar os arquivos 
que fazem o site funcionar. Já o Nginx foi usado depois para colocar esses arquivos no ar e 
permitir que o site seja aberto no navegador.

A imagem é como um modelo que guarda tudo o que precisa para criar a aplicação. Já o container
 é esse modelo funcionando de verdade.
