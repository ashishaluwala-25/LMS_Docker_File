FROM ubuntu
WORKDIR /webapp
COPY . /webapp
RUN apt update -y
RUN apt install npm -y
RUN npm install
RUN npm run build
RUN apt update -y
RUN apt install nginx -y
RUN rm -rf /var/www/html/*
RUN cp -r dist/* /var/www/html/
CMD [ "nginx", "-g", "daemon off;" ]
