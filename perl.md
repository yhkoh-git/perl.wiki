
$ls -lh
$clear
$vim test.txt
$touch test.txt
$cat test.txt
$less(more)


msys2의 root는 "/c/msys64/" 임

bash는 $PATH, perl은 @INC

[--------------------------------------------------------------------------------
https://m.blog.naver.com/occidere/220821140420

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
