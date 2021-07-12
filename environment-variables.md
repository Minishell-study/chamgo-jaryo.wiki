-----
# 주의사항

##### envp 에 _=value 에는 지금 수행중인 프로그램인 /현재절대경로/minishell 이 들어가있다.
##### env 나 printenv 를 수행할 때 bash 와 동일하게 출력하고싶다면, bash 와 동일한 value로 바꿔줘야한다.
-----
https://stackoverflow.com/questions/2821043/allowed-characters-in-linux-environment-variable-names

환경 변수 이름은 알파벳(소문자, 대문자 모두 허용), 숫자, _(언더바) 의 경우에 허용된다.

"echo $naMe123_test*cat" 를 수행하면 $기호에 의해 환경변수를 찾기 시작는데,

*은 환경변수 이름에 허용되지 않기때문에 naMe123_test 를 환경변수 이름으로 인식한다.

naMe123_test 라는 이름의 환경변수가 있다면 (만약 naMe123_test=YLEE 라면)

"echo $naMe123_test*cat" 는 $naMe123_test = YLEE 로 변환한 뒤 그 뒷 부분을 출력하여 YLEE*cat 을 출력하게된다.

일반적으로 echo "$PWD is here'를 수행했을 때 현재경로 is here 로 출력되는 것도 space 가 환경변수 이름으로 혀용되지 않기때문에

$부터 space 전까지의 문자를 환경변수 이름으로 인식하여 변수값을 찾아 출력하기 때문이다.

---------------
case to think about

`bash-3.2$ echo 1 > "$USER"`

`bash-3.2$ cat "$USER"`

`1`

`bash-3.2$ echo "$USER"`

`DEFT`