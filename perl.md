
[http://gypark.pe.kr/wiki/Perl/%EC%A0%95%EA%B7%9C%ED%91%9C%ED%98%84%EC%8B%9D]

[https://www.nemonein.xyz/2019/09/2510/   ----------------------------------------

perl one-liner

$perl -i.bak -pe 's/touch/rough/' file
-i(in-place edit) : stout으로 출력하지 않고 입력받은 파일에 직접 수정작업을 한다.
     단, -i.bak 등으로 조정하면 입력받은 파일은 수정되고, 수정되기 이전 원본은 "*.bak"파일로 보존한다.
-p(print) : while(<>){....} continue { print or die "$!\n";}
-e(execute) 또는 -E : 실행할 명령, -E는 좀 더 확장된 명령을 쓰게 해 준다.
-n : -p와 같지만 print명령이 빠져 있다.

# simplest one-liner program
   perl -e 'print "hello world!\n"'

# add first and penultimate columns
   perl -lane 'print $F[0] + $F[-2]'

# just lines 15 to 17
   perl -ne 'print if 15 .. 17' *.pod

# in-place edit of *.c files changing all foo to bar
   perl -p -i.bak -e 's/\bfoo\b/bar/g' *.c

$perl -ne "print if ( /search/ )" inputfile.txt > outputfile.txt

-----------------------------------------------------
perl oneliner도 awk처럼 BEGIN END블럭을 사용가능합니다.

cat xxx | perl -lne 'if (/[0-9]+m(.+)s/) { $s+=$1; } END { print $s/$. }'

$s변수에 매칭된 숫자가 누적되고 
모든 라인을 읽은 후 END 블럭에서 $.으로 현재 라인번호를 담고 있으니 
END블럭에서는 맨마지막 라인번호가 들어가게 되니 평균이 구해집니다.

그리고 perl one liner에서 a(autosplit) 옵션은 읽은 라인의 필드를 공백(명시적으로 지정하지 않을경우)으로 분리하는 옵션으로 
위의 경우에는 필요가 없는 옵션입니다.

perl에 -lane을 붙이면 grep처럼 쓸 수 있는데... 
알다시피 perl의 regular expression에서 match되는 것은 숫자 변수가 붙으니까...

-------------------------------------------------------
특정 문자열이 있는 경우 반복되는 파일이름을 인쇄하고자 할 경우

$perl -ne 'print $ARGV[0] if(/needle/)' haystack.txt
-n 또는 -p 스위치를 사용할 때 ARGV 가 채워지지 않기 때문에이 방법은 작동하지 않습니다. 이 문제를 해결할 방법이 있습니까?
즉, $ARGV[0] 을 사용하면 실제 파일 이름이 표시되지 않습니다. 이는 액세스되기 전에 제거되어 $ARGV 저장되기 때문입니다.

$perl -lne 'print $ARGV if(/needle/)' haystack.txt
-l : 인쇄물에 개행문자를 추가

$ARGV : Contains the name of the current file when reading from <> .

$ARGV 와 $ARGV[0]은 두 가지 변수입니다. 
$ARGV[0]은 @ARGV 배열의 첫 번째 요소를 참조하는 반면 $ARGV는 완전히 다른 변수인 스칼라입니다.


[https://m.blog.naver.com/whdgml1996/222036754903   ----------------------------------------

export는 쉘에서 환경변수를 사용할 수 있도록 해주었습니다. 하지만 쉘에서 export 만으로 실행된 명령어는 해당 명령어가 실행된 터미널이 종료되면 효력이 사라지게 됩니다. 
때문에 우리는 환경변수를 영구화 하기 위해서 직접 저장을 해주어야 합니다. 리눅스에서 환경 변수는 크게 2가지 종류가 있습니다. 
전역적으로 사용하는 환경변수(모든 유저가 사용할 수 있는)와 특정 유저만이 사용할 수 있는 환경변수가 바로 이 두가지 입니다.
​
3-1. 전역 환경변수 추가
 특정한 환경에서 사용되는 환경변수는  /usr/bin/env에 볼 수 있습니다. 이 곳에서 변수명을 지정해 줄 수도 있고, 윈도우에서 PATH라는 환경변수를 지정해줄 때, 한 번에 여러개의 경로를 하나의 변수에 집어넣어서 PATH 라는 환경변수에 여러 값을 관리하는 것과 같은 형태로 만들어 줄 수도 있습니다. 먼저 PATH에 값을 추가하는 방법을 알아 보겠습니다.

터미널을 열고 echo PATH 라는 명령어를 입력하면 아래와 같이 PATH내에 포함된 경로들을 볼 수 있습니다.
각 경로들은 콜론을 구분문자로 가지고 있습니다.
$env | grep ^PATH
:을 \n으로 대체해서 출력해 보겠습니다.
$env | grep ^PATH | sed 's/:/\n/g'

일반적으로 전역 환경변수를 저장할때는 /etc/profile 이라는 파일에 저장합니다.

이 파일에 아래와 같이 PATH에 추가해주시면 됩니다.
export PATH=${PATH}:/usr
그 뒤에 아래 명령어로 수정된 파일을 반영해 줍니다. (bash를 재시작하셔도 무방합니다.)
source /etc/profile
이제 다시 PATH를 확인해보면...
성공적으로 반영된 것을 볼 수 있습니다.

만약, path 변수 말고도 JAVA_HOME과 같은 변수를 새로 추가한다고 하면
아래와 같은 줄을 추가해 주시면 됩니다.
export ﻿JAVA_HOME=/Library/Java/JavaVirtualMachines/
​
앞서 변경한 파일은 /etc/profile이었지만 profile의 이름을 가진 파일은 하나가 아닙니다. 
리눅스의 홈디렉터리에서도 이러한 설정파일을 볼 수 있습니다. 
# ls -al ~/ | grep .profile

홈디렉터리에 profile이라는 파일이 존재하기도 하는데 이는 쉘 상관이 없이 사용이 되지만, 유저에는 종속적인 파일이라는 것을 알 수 있습니다. 일반적으로 관리자의 권한을 가진 것이 아니라면 이런식으로 etc 내부의 설정파일을 직접 건드리는 것은 권장되지 않습니다. /etc에 파일을 잘못 건드렸다가 설정이 꼬이면 모든 사용자가 영향을 받기 때문입니다. 
이러한 이유로 환경변수 추가와 같이 설정을 변경해 줄 때는 ~/.profile 이나 ~/.bash_profile 과 같이 사용자에 종속된 파일을 건드리는 것이 훨씬 권장됩니다. 
지금까지 살펴본 profile 과 더불어 뒤에서 나올 bash_profile, bashrc 모두 환경변수와 같은 설정을 추가하는 방법은 동일합니다.
​
3-2. 특정 쉘 한정 전역/지역 환경변수 추가

우리가 리눅스에서 익숙하게 사용하는 쉘은 bash 쉘입니다. 하지만 쉘은 bash 외에도 여러 종류가 존재합니다. 예전에는 MAC OS의 기본 쉘이 bash 쉘이었지만, 최근 들어서는 zshell을 사용합니다. 
앞서 살펴본 .profile은 어떤 쉘을 사용하던 환경변수에 적용이 됩니다. 

하지만 etc/bashrc, ~/bashrc, ~bash_profile 등은 특정 쉘에 한정되어서 사용이 됩니다. 
이 중  etc/bashrc 와 같이 설정파일이 저장된 /etc 디렉터리 내에 존재하는 파일의 경우에는 쉘에 한정적이지만 파일의 내용에서 변경된 설정이 모든 유저들에게 적용이 됩니다. 

반대로 홈 디렉터리에 존재하는 ~/.bashrc, ~/.bash_profile, ~/.zshrc, ~/zprofile과 같은 파일들의 경우에는 특정 유저 및 쉘 모두에 종속되게 됩니다. 

3-3. .bash_profile vs .bashrc

앞서 일반적으로 리눅스 기반의 (bash shell을 사용하는) 운영체제에서 홈디렉터리에 ls -al을 보면 환경변수를 설정할 수 있는 파일이 ~/.bash_profile(존재하지 않을 수도 있습니다.)와 ~/.bashrc 이렇게 2가지가 존재한다고 하였습니다. 
이 두 파일의 차이점은 무엇일까요? 이를 이해하기 위해서는 우선, non-login shelll과 login shell의 차이점에 대해서 알아야 합니다.

 login shell은 쉘을 실행할 때, 로그인이 필요한 경우를 말합니다. 일반적으로 ssh로 로그인을 하거나, su 명령어로 다른 계정으로 접속을 할때, 우리는 터미널에 패스워드를 치며, 명시적인 로그인 과정을 거치게 됩니다. 이렇게 로그인 과정을 거쳐서 들어오게 된 쉘을 login shell 이라고 합니다.

 non-login shell은 login shell의 반대로 쉘을 실행할 때, 로그인이 필요하지 않은 쉘을 의미합니다. 우리가 우분투나 MAC에서 터미널을 띄울 때를 생각해보면 직접적으로 패스워드를 입력한 기억은 없을 것입니다. 또한, bash 내에서 새로운 bash를 띄울 때 역시 명시적으로 패스워드를 입력받지 않습니다. 

이제 다시 본론으로 돌아와서 ~/.bashrc의 처음에 존재하는 주석을 읽어 보겠습니다.

방금 보았던 non-login shell이라는 말이 보입니다. bashrc는 non-login shell에서 동작하는 것입니다. 이 외에도 rc 계열의 모든 파일들은 non-login shell에서 실행이 됩니다.

반대로 bash_profile은 login shell에서 실행됩니다. bash_profile과 더불어 홈 디렉터리의 profile, /etc/profile 역시 login-shell에서 실행이 됩니다.

​하지만 ssh로 로그인을 해서 환경변수를 사용해보신 분이면 아시겠지만 ~/.bashrc에 있는 환경변수를 login shell에서도 사용을 할 수 있습니다. 여기서 알고 넘어가야 하는 건 login shell에서 실행되는 파일들은 non-login shell에서 실행되는 파일을 포함한다는 것입니다. 

이는  ~/.profile 의 코드에서 확인할 수 있습니다.
하지만 여기서 한가지 의문이 더 남습니다. 제가 방금 보여드렸던 예제 중에서 non-login shell을 사용하여서 /etc/profile을 변경하였는데 성공적으로 반영이 되었습니다. 
분명 non-login shell에서는 동작을 하지 않아야 하는데 말이죠. 이에 대한 이유는 바로 우리가 사용하는 GUI식 운영체제에 들어 있습니다. 운영체제에서는 해당 값을 읽어들이지 않으면 설정 정보들을 읽어올 수 없기 때문에 이에 대한 정보들을 로그인 시에 DisplayManager에서 읽어 옵니다. 이러한 이유로 non-login shell에서도 login shell 실행 시 로드가 되는 변수들을 참조할 수 있는 것입니다.

--------------------------------------------------------------------------------------------------]

$ls -lh
$clear
$cd /
$pwd -W
$mkdir test2
$vim test.txt
$touch test.txt
$cat test.txt
$less(more)
$mv test.txt ./test2
$cp test.txt test2.txt


msys2의 root는 "/c/msys64/" 임

bash는 $PATH, perl은 @INC

[https://m.blog.naver.com/occidere/220821140420-----------------------------------------------------
현재 지정된 환경변수를 출력하는 명령어는 printenv 이다.

리눅스에서 사용하는 명령어들도 결국 일종의 실행파일인데 명령어 입력 시 환경변수에 잡혀있는 PATH를 따라가서 해당 파일이 실행되는 원리로 명령어가 작동된다는 것이다. 즉, mkdir, ls 등의 명령어도 결국 저 path 경로에 저장되어 있다는 얘기이다.
export를 통한 path 설정은 일시적인 것으로 로그아웃 하면 다시 기본 설정으로 돌아간다.
----------------------------------------------------------------------------------]

$echo $PATH
$export PATH=/Users/ketep/perl5/bin:$PATH

@INC 내용 확인
$perl -e 'print join "\n", @INC'
$perl -E 'say for @INC'
$export PERL5LIB=/Users/ketep/perl5/lib/perl5
