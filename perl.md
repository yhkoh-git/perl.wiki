msys2의 root는 "/c/msys64/" 임

bash는 $PATH, perl은 @INC

$echo $PATH
$export PATH=   :%PATH



@INC 내용 확인
$perl -e 'print join "\n", @INC'
$perl -E 'say for @INC'
$export PERL5LIB=/Users/ketep/perl5/lib/perl5
