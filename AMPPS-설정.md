# AMPPS 다운로드

> AMPPS는 Apache, Mysql, PHP, FTP, Python, MongoDB를 로컬에서 쉽게 설정해주는 패키지입니다.

> 아래 링크에 가서 AMPPS를 본인의 OS 환경에 맞게 다운로드 합니다.

<a href="http://www.ampps.com/downloads" target="_blank">AMPPS 다운로드</a>

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%203.38.15.png)

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%203.38.24.png)


# AMPPS 설치
## Mac OSX

> AMPPS-3.3.dmg를 다운로드 받아 실행하고 Applications 폴더로 이동한다.

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%203.39.27.png)

> 응용프로그램 > AMPPS > Ampps.app을 실행한다.

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%203.40.50.png)

## Windows

> exe파일을 다운로드 받아 설치를 시작한다.

![](http://www.ampps.com/docs/images/2/28/Install_first.jpg)

![](http://www.ampps.com/docs/images/9/95/Path.jpg)

![](http://www.ampps.com/docs/images/3/33/Finish.jpg)


# 설정하기

> AMPPS를 실행한다. (Windows, Mac 동일)

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%203.41.42.png)

> 좌측에 Apache 를 누르고 Configuration 을 누른다.

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%204.01.31.png)

> httpd.conf 파일을 열어 Listen 80 을 9000 포트로 변경한다.

> *포트를 변경하지 않아도 상관없지만 포트를 변경하는것을 추천*

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%204.01.46.png)

> www 폴더 경로 두곳을 변경한다.

> *www 폴더는 Github의 Repository 경로로 변경한다.*

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%204.57.50.png)

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%204.58.11.png)


> 설정한 경로에 info.php를 만들고 

> ``` php
<?php
phpinfo();
echo '<pre>';
print_r(get_loaded_extensions());
?>
```

> 위처럼 코딩후 저장한다.

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%205.04.02.png)

# Apache 구동

> Control Center에서 Apache를 start한다.

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%205.03.09.png)

> http://localhost:9000/로 접속해서 php가 구동되는지 확인한다.

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%205.04.37.png)

<a href="http://localhost:9000/" target="_blank">document Root</a>

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%205.04.54.png)
<a href="http://localhost:9000/ampps-admin" target="_blank">ampps-admin</a>

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%205.05.13.png)
<a href="http://localhost:9000/ampps" target="_blank">ampps 설정</a>


# Github 클론

> Source Tree에서 add Repository 버튼을 눌러 PROJECTLAMA를 클론한다.

> ```
git repository 주소:
https://github.com/PROJECTLAMA/lama.git
```

![](https://github.com/PROJECTLAMA/lama/blob/storage/ampps/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-10-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%205.05.47.png)


> 코딩 작업은 local에서 진행하고

> 코딩이 완료되면 github에 최종본을 커밋 후 서버 담당자가 운영서버에 반영한다.