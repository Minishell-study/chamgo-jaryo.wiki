bash 에서 multi pipe 가 수행될 때 병렬형으로 진행된다

ex) cat | cat | ls 실행 시 ls 가 출력되고, cat 에 들어갈 input 을 기다리는데, \n 이 cat 개수만큼 들어가면 종료된다.


--- 이해 안 되는 예시 (1): redirection은 어떻게든 먼저 다루어지는 듯?

`bash-3.2$ ls | wc `

`       6       6      47`

`bash-3.2$ ls | wc | cat > 1`

`bash-3.2$ cat 1`

`       7       7      49`

