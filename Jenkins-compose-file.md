```
version: '3'
networks: 
  mynet: 
    driver: bridge
services:
 jenkins:
  container_name: jenkins
  image: jenkinsci/blueocean
  ports:
  - 6000:5000
  - 8888:8080
  volumes:
  - "~/opt/jenkins/jenkins_home:/var/jenkins_home"
  - "~/.m2:/root/.m2"
  networks:
  - mynet
```