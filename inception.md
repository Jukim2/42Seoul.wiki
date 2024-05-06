참고 : https://jukim2.github.io/dev/inception/
# 프로젝트 소개
Inception은 도커를 이용해보는 프로젝트입니다.

최종 목적은 가상 머신 안에 3개의 도커 컨테이너(NGINX, Wordpress, MariaDB)를 띄워서, wordpress page를 호스팅해보는 것이 목적입니다.

<br>

# 프로젝트 실행
1. .env 파일을 생성하여 docker-compse와 같은 경로에 포함시켜줍니다.
2. .env 파일에는 $NEW_USER $NEW_USER_PASSWORD $ADMIN_USER  $ADMIN_USER_PASSWORD $ADMIN_USER_EMAIL $DB_NAME이 포함되어야 합니다.
3. srcs/wordpress/Download.sh의 wp core install --url=localhost로 수정해줍니다.
4. docker compose의 volume 경로를 알맞게 수정해줍니다.
5. make나 make up을 통해 dockcer compose를 작동시켜줍니다. (Docker가 켜져있는지 확인)
6. 웹 브라우저에서 https://localhost로 접속합니다.

<br>

# 느낀 점

기본적인 docker의 사용 방법부터 사용 목적을 알게되었습니다. docker file, docker compose를 이용해서 멀티 컨테이너 환경에서 효율적으로 컨테이너를 관리하여 최종적으로 원하는 서비스를
배포하고, 실제로 실행이 되는 것을 확인해보니 도커의 효율성을 체감하게되었습니다.