우선, 서버 구동에 필요한 Jar을 다운로드 받아야 합니다. 그 전에, Wget 명령어를 먼저 설치 해 볼까요?

    apt-get install wget

이제 Wget이 설치되었습니다. 이제 다운로드를 받아 볼까요?

먼저, 서버를 구동할 폴더를 먼저 만듭시다.

    mkdir mcserver & cd mcserver

이제, 서버 Jar을 다운로드 받겠습니다.

여기에 몇몇 마인크래프트 서버의 설치 명령어가 있습니다. 전체 목록은 [[여기|VVPS 서비스에 마인크래프트 설치하기(부록: 마인크래프트 서버의 다운로드 명령어)]]를 확인해 주세요.

Spigot 1.12.2

    wget -O=server.jar https://yivesmirror.com/files/spigot/spigot-1.12.2-R0.1-SNAPSHOT-b1420.jar

Spigot 1.11.2

    wget -O=server.jar https://yivesmirror.com/files/spigot/spigot-1.11.2-R0.1-SNAPSHOT.jar

CraftBukkit 1.5.2

    wget -O=server.jar https://yivesmirror.com/files/craftbukkit/craftbukkit-1.5.2-R1.0.jar

축하합니다. 서버 구축을 마쳤습니다. [[이제 서버를 시작해 볼까요?|VVPS 서비스에 마인크래프트 설치하기(3: 서버 구동)]]