bash 에서 multi pipe 가 수행될 때 병렬형으로 진행된다

ex) cat | cat | ls 실행 시 ls 가 출력되고, cat 에 들어갈 input 을 기다리는데, \n 이 cat 개수만큼 들어가면 종료된다.
