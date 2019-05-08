 goto ${PROJ_DIRECTORY}

 cd DockerExample
 docker build -t nginx_ffunc -f Dockerfile_ngx_ffunc .
 docker run -d -p 80:80 --name testffunc nginx_ffunc