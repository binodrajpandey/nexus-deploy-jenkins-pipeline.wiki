```
version: '3'
networks: 
  mynet: 
    driver: bridge
services:
 nexus:
  container_name: nexus
  image: sonatype/nexus3
  ports:
  - 8081:8081
  volumes:
  - "~/opt/nexus/nexus-data:/nexus-data"
  networks:
  - mynet
```