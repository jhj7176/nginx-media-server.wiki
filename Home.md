## nginx-media-server

- repository : https://github.com/jhj7176/nginx-media-server/tree/feature/vod-module
- 실행환경
  - macos 또는 linux (window는 테스트 해보지 못함)
  - docker 설치 필요

- 출처
  - nginx-vod-module : https://github.com/kaltura/nginx-vod-module
  - nginx-media-server : https://github.com/woonizzooni/nginx-media-server
    - 참고 : https://woonizzooni.tistory.com/entry/Docker-NGINX-MEDIA-SERVER-%EB%A7%8C%EB%93%A4%EA%B8%B0

- vod path mapping
```bash
## nginx-media-server/docker/docker-compose.yaml

# volumes 에서 로컬 경로(절대경로or상대경로) : docker container 내부 경로(nginx.config의 vod server 설정의 root 경로)
# ../media:/media
# container가 실행되는 로컬경로 : container 내부 경로
# http://localhost:8080/hls/BigBuckBunny.mp4/index.m3u8의 url play 시 
# container 내부의 nginx.conf의 http server /hls설정에서 root media; 인 경우,
# docker-compose.yaml volumes의 설정에 따라 매핑된 로컬경로 ../media를 향하게됨. 

# port
# 외부에서 접근하는 포트(client에서 접근할 port) : container 내부 포트 (nginx.conf에서 사용할 포트)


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
cd nginx-media-server

git checkout feature/vod-module

cd docker

sh build-docker.sh
# 인터넷 연결 필요. docker 설치 필요.
# build-docker.sh에서 docker image repo를 변경필요. 
```

* Run the following:
```bash
git clone https://github.com/jhj7176/nginx-media-server.git
cd nginx-media-server

git checkout feature/vod-module

cd docker

sh start-docker.sh
# docker폴더 내 경로에서 docker compose up -d로도 실행 가능. 

# url 예시
# vod streaming : docker-compose.yaml, nginx.conf에서 vod 파일 루트 경로 매핑 필요.
# vod streaming url : http://localhost:8080/hls/BigBuckBunny.mp4/index.m3u8
# live streaming url : rtmp://localhost:1935/live/test
```

* Test Publishing Stream
```bash
ffmpeg -f avfoundation -video_device_index 1 -audio_device_index 0 -i "default" \
-c:v libx264 -vf "yadif" -r 24 -s 1280x720 -b:v 1200k \
-minrate 1200k -maxrate 1200k -bufsize 1200k  -pix_fmt yuv420p \
-profile:v baseline -x264-params keyint=48:keyint_min=24:scenecut=0:bframes=0 \
-c:a libfdk_aac -b:a 128k -ar 44100 \
-f flv rtmp://localhost:1935/live/test

# -f flv는 FFmpeg가 rtmp://localhost:1935/live/test 주소로 비디오 스트림을 FLV 형식으로 전송
# 1935 port 및 live 주소는 nginx.conf에 rtmp listen 1935 { applicatin live} 설정에 따름. test는 입력소스에서 임의의 값으로 지정. 
# client에서는 rtmp://localhost:1935/live/test 주소를 이용하여 player에서 play 가능
```

- 예시 play 화면캡처
https://github.com/user-attachments/assets/39a03a20-c6cb-458d-9e9b-dacdc68d0dbf
