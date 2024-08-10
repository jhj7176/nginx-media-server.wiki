## nginx-media-server

- 실행환경
  - macos 또는 linux
  - docker 설치 필요

- 출처
  - nginx-vod-module : https://github.com/kaltura/nginx-vod-module
  - nginx-media-server : https://github.com/woonizzooni/nginx-media-server
    - 참고 : https://woonizzooni.tistory.com/entry/Docker-NGINX-MEDIA-SERVER-%EB%A7%8C%EB%93%A4%EA%B8%B0

- vod path mapping
```bash
## docker-compose.yml

## volumes 에서 로컬 경로(절대경로or상대경로) : docker container 내부 경로(nginx.config의 vod server 설정의 root 경로)

services:
  nginx-media-server:
    image: hyeongjin0319/nginx-media-server:latest
    container_name: nginx-media-server
    platform: linux/amd64
    ports:
      - "1935:1935"
      - "8080:8080"
    volumes:
      - ../media:/media  
      - ../nginx-config/nginx/nginx.conf:/etc/nginx/nginx.conf
      - ../logs:/var/log/nginx
    restart: unless-stopped

```

* Build the following:
```bash
git clone https://github.com/jhj7176/nginx-media-server.git
cd nginx-media-server/docker
sh build-docker.sh
# 인터넷 연결 필요, mac 또는 리눅스 환경에서 실행할 것.
# build-docker.sh에서 docker image repo를 변경필요. 
```

* Run the following:
```bash
git clone https://github.com/jhj7176/nginx-media-server.git
cd nginx-media-server/docker
sh start-docker.sh
# vod streaming : docker-compose.yaml, nginx.conf에서 vod 파일 루트 경로 매핑 필요.
# vod streaming url : http://localhost:8080/hls/BigBuckBunny.mp4/index.m3u8
# live streaming url : rtmp://localhost:1935/live/test
```