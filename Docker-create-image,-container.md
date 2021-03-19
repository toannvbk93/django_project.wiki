Login to docker hub on local <br/>
`docker login`<br/>
Create Docker Image
1. Create repository: https://hub.docker.com/repository/create<br/>
eg: **toannvbk/django-project**<br/>
2. Create Dockerfile<br/>
`vi Dockerfile`<br/>
push content for Dockerfile<br/>
`FROM busybox`<br/>
`CMD echo "Hello world! This is 2020-09-test."`<br/>

Build DockerFile<br/>
`docker build - < Dockerfile`<br/>
Or<br/>
`docker build .`<br/>
Or <br/>
`docker build --tag python-docker .`<br/>
→ Docker will create image on local with id eg: **9736d7eb35b9**<br/>
For run image:<br/>
`docker run 9736d7eb35b9`<br/>
This is step image will run with container, eg: **c2c4f119039a**<br/>
For show container: `docker ps -a.`<br/>
Push to image in Dockerhub<br/>
`docker commit c2c4f119039a latest`<br/>
`docker tag latest:latest toannvbk/django-project`<br/>
`docker push toannvbk/django-project:latest`<br/>
We can view result on dockerhub<br/>
Now, we can pull image from dockerhub:<br/>
`docker pull toannvbk/django-project:latest`<br/>
For show pulled image: `docker images`<br/>
And run image: `docker run toannvbk/django-project`<br/>

Create requirement.txt file

`pip3 freeze > requirements.txt`


Process flow:<br/>
1. Create Dockerfile, requirement.txt<br/>
2. Create image with command:<br/>
`docker build --tag python-docker .`<br/>
3. Create container:<br/>
`docker build --tag python-docker .`<br/>
Or<br/>
`docker run --publish 8000:5000 python-docker`<br/>





