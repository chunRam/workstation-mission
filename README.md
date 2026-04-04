# 개발 워크스테이션 구축

## 1. 프로젝트 개요
본 프로젝트는 코드가 작성되는 환경인 '개발 워크스테이션'을 직접 구축하고 관리하는 것을 목표로 합니다.
터미널, Docker, Git을 통해 개발 환경을 세팅하고, 다른 환경이나 팀원 간에도 동일하게 동작하는 재현 가능한 실행 환경을 구성하며 관리하는 방법을 실습합니다.

## 2. 실행 환경
- **OS**: macOS 15.6.1
- **터미널 / 쉘**: zsh (`/bin/zsh`)
- **Docker 버전**: 28.5.2, build ecc6942
- **Git 버전**: 2.50.1 (Apple Git-155)

## 3. 수행 체크리스트
- [x] **터미널 기본 조작**: 디렉토리 관리 및 파일 조작
- [x] **권한 실습**: 파일/디렉토리 최소 1개 권한 변경 전후 비교
- [x] **Docker 기초**: 설치, 데몬 확인, 이미지/컨테이너 목록 및 로그 점검
- [x] **기본 컨테이너 실행**: `hello-world` 및 `ubuntu` 진입 실습 (attach/exec 비교)
- [x] **커스텀 이미지 빌드**: 베이스 이미지 선택 및 Dockerfile을 통한 커스텀
- [x] **포트 매핑**: 호스트-컨테이너 간 접속 증명
- [x] **스토리지 관리**: 바인드 마운트 (동기화) 및 Docker 볼륨 (영속성) 검증
- [x] **Git 및 협업 세팅**: Git 로컬 설정 및 VSCode-GitHub 연동

---

## 4. 수행 검증 내용

### 4.1 터미널 조작 로그 기록
```bash
$ pwd
/Users/gimtaeu/Downloads/workstation-mission
$ mkdir -p codyssey && cd codyssey && touch 1.txt
$ ls -la
total 0
drwxr-xr-x@  3 gimtaeu  staff   96 Apr  2 18:14 .
drwxr-xr-x@ 11 gimtaeu  staff  352 Apr  2 18:14 ..
-rw-r--r--@  1 gimtaeu  staff    0 Apr  2 18:14 1.txt
$ cp 1.txt 2.txt && mv 2.txt 3.txt
$ echo "hello" > 3.txt && cat 3.txt
hello
```

### 4.2 권한 조작 전/후
```bash
$ touch perm_file.txt && mkdir perm_dir && ls -ld perm_file.txt perm_dir
drwxr-xr-x@ 2 gimtaeu  staff  64 Apr  2 18:14 perm_dir
-rw-r--r--@ 1 gimtaeu  staff   0 Apr  2 18:14 perm_file.txt
$ chmod 755 perm_file.txt && chmod 700 perm_dir && ls -ld perm_file.txt perm_dir
drwx------@ 2 gimtaeu  staff  64 Apr  2 18:14 perm_dir
-rwxr-xr-x@ 1 gimtaeu  staff   0 Apr  2 18:14 perm_file.txt
```

### 4.3 Docker 점검 및 기본 운영명령
```bash
$ docker --version
Docker version 28.5.2, build ecc6942

$ docker info | head -n 12
Client:
 Version:    28.5.2
 Context:    orbstack
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.29.1
    Path:     /Users/gimtaeu/.docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v2.40.3
    Path:     /Users/gimtaeu/.docker/cli-plugins/docker-compose

$ docker images
REPOSITORY    TAG       IMAGE ID       CREATED      SIZE
hello-world   latest    eb84fdc6f2a3   9 days ago   5.2kB

$ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
5fa9e865e32b   hello-world   "/hello"   39 seconds ago   Exited (0) 38 seconds ago             lucid_mcnulty
```

### 4.4 컨테이너 실행 기본 실습
**hello-world 실행 로그**
```bash
$ docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
58dee6a49ef1: Pull complete
Digest: sha256:452a468a4bf985040037cb6d5392410206e47db9bf5b7278d281f94d1c2d0931

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**ubuntu 실행 및 내부 접근 로그**
```bash
$ docker run -itd --name my_ubuntu ubuntu bash
1da8c8a77e6ad35bc8a3d58688119a99c2748c60b9828ea9f0659448b8b630ed
$ docker exec my_ubuntu ls -l / | head -n 4
total 12
lrwxrwxrwx   1 root root   7 Apr 22  2024 bin -> usr/bin
drwxr-xr-x   1 root root   0 Apr 22  2024 boot
drwxr-xr-x   5 root root 340 Apr  2 09:15 dev
```
> **💡 컨테이너 종료/유지(attach/exec 차이) 정리**
> - **`attach`**: 컨테이너의 메인 프로세스(PID 1)에 직접 붙습니다. 쉘로 접속할 경우, 탈출(exit 혹은 Ctrl+C)하면 메인 프로세스가 종료되어 **컨테이너도 함께 종료**됩니다.
> - **`exec`**: 이미 실행 중인 컨테이너에 새로운 프로세스(명령어)를 추가로 실행하여 진입합니다. 여기서 작업을 마치고 탈출하더라도 원래 컨테이너의 본래 프로세스는 계속 실행되므로 **컨테이너가 종료되지 않고 유지**됩니다.

### 4.5 커스텀 Dockerfile 실습
- **활용 베이스 이미지:** `nginx:alpine`
- **커스텀 포인트 목적 요약:** 커스텀 HTML 페이지를 교체하여 나만의 정적 웹 서버 이미지 확보
```bash
$ docker build -t my-custom-nginx:1.0 .
#1 [internal] load build definition from Dockerfile
#1 transferring dockerfile: 143B done
#1 DONE 0.0s
...
#7 exporting to image
#7 writing image sha256:... done
#7 naming to docker.io/library/my-custom-nginx:1.0 done
#7 DONE 0.0s
```

### 4.6 포트 접속 테스트 내역
> [!NOTE] 접속 성공 화면 (curl 테스트 내역)
```bash
$ docker run -d -p 8080:80 --name web-1 my-custom-nginx:1.0
48611fc1362715156362f3b971684d854a48aa09d87225546744cdfd285f1cca
$ curl localhost:8080
<h1>Hello Custom NGINX</h1>
```

### 4.7 데이터 변경/영속성 테스트
**바인드 마운트 (호스트 변경 반영 검증)**
```bash
$ docker run -d -p 8081:80 -v /Users/gimtaeu/Downloads/workstation-mission/site:/usr/share/nginx/html --name web-bind my-custom-nginx:1.0
c0d6b010ea8f4aebce31c71b77828b03add80dc96967aab902e65478fee007fe
$ curl localhost:8081
<h1>Hello Custom NGINX</h1>

$ echo "<h1>Updated by bind mount</h1>" > site/index.html
$ curl localhost:8081
<h1>Updated by bind mount</h1>
```

**Docker 볼륨 (컨테이너 삭제 후 영속성 검증)**
```bash
$ docker volume create mydata
mydata
$ docker run -d -v mydata:/data --name vol-test ubuntu sleep infinity
a77ee4516c67cab6a04782faa8df8a1e3bd67a61773d7a7f3945a1ae2fb153aa
$ docker exec vol-test bash -c "echo \"preserved_data\" > /data/1.txt"
$ docker rm -f vol-test
vol-test
$ docker run -d -v mydata:/data --name vol-test-2 ubuntu sleep infinity
0d419bd110017431167c6668edd7f9d5951e5166e9561684f8552e8792569b86
$ docker exec vol-test-2 cat /data/1.txt
preserved_data
```

### 4.8 Git 정보 및 Github 연동
```bash
$ git config --list
credential.helper=osxkeychain
init.defaultbranch=main
user.name=Taewoo
user.email=young12279@ptu.ac.kr
core.excludesfile=~/.gitignore_global
remote.origin.url=https://github.com/chunRam/workstation-mission.git
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
```
> [!NOTE] VSCode-Github 연동 증명
> (이곳에 연동된 스크린샷 캡쳐 링크를 나중에 삽입하세요)

---

## 5. 트러블슈팅

### 트러블슈팅 1
- **문제 발생**: 
- **원인 가설**:
- **확인 과정**:
- **해결/대안**:

### 트러블슈팅 2
- **문제 발생**:
- **원인 가설**:
- **확인 과정**:
- **해결/대안**:
