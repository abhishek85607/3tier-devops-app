FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx","-g", "daemon off;"] 
LABEL org.opencontainers.image.source="https://github.com/abhishek85607/3tier-devops-app"
