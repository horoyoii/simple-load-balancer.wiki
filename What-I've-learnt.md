## HTTP  

### singleton is bad, then what?  
[why?](https://softwareengineering.stackexchange.com/questions/40373/so-singletons-are-bad-then-what)  
[DI](https://poqw.github.io/di_1/)  


### newFixedThreadPool vs newCachedThreadPool  
newCachedThreadPool의 경우 task를 처리할 worker가 없으면 큐에 들어가는 것이 아닌, 즉시 하나 더 생성한다.  
LB의 경우 traffic마다 thread 생성하면 문제가 되기에, FixedThreadPool이 적합  

[어떤 쓰레드풀 타입을 선택해야할까](https://stackoverflow.com/questions/949355/executors-newcachedthreadpool-versus-executors-newfixedthreadpool)  
[executorService.execute() 함수 자체는 동기화가 필요없나?](https://stackoverflow.com/questions/17162150/do-i-need-to-synchronize-executorservice-execute)  



### 멍청한 프락시 문제  
[설명 1](https://goodgid.github.io/HTTP-Keep-Alive/)  
[설명 2](https://yeojin-dev.github.io/blog/dumb-proxy/)  


### Not Support HTTP Pipelining.  
[mozila](https://developer.mozilla.org/ko/docs/Web/HTTP/Connection_management_in_HTTP_1.x)  


### gradle 사용 : build tool  

### lombok + slf4j - logback 사용  
[Logging 를 위한 slf4j - logback 사용](https://github.com/horoyoii/simple-load-balancer/wiki/lombok%EA%B3%BC-slf4j-%EC%99%80-logback)  

### Load balancing algorithm  
##### 3.1. IP hashing 구현  [code](https://github.com/horoyoii/simple-load-balancer/wiki/ip-hashing-%EA%B5%AC%ED%98%84)  


 