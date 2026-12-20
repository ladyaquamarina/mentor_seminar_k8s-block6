# Сборка игрового образа 2048.
#
# Перед сборкой склонируйте статику игры рядом с этим файлом:
#
#   git clone https://github.com/gabrielecirulli/2048.git
#
# (если образ game-2048:v1 собран в блоке 5 — он уже в minikube,
#  собирать заново не нужно)

FROM nginx:1.27-alpine

COPY 2048/ /usr/share/nginx/html/

EXPOSE 80
