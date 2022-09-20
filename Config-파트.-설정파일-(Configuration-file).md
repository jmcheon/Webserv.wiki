# 설정파일 요구사항 
* Choose the port and host of each ’server’.
* Setup the server_names or not.
* The first server for a host:port will be the default for this host:port (that means
it will answer to all the requests that don’t belong to an other server).
* Setup default error pages.
* Limit client body size.
* Setup routes with one or multiple of the following rules/configuration (routes wont
be using regexp):
  > Define a list of accepted HTTP methods for the route.

  > Define a HTTP redirection.

  > Define a directory or a file from where the file should be searched (for example,
if url /kapouet is rooted to /tmp/www, url /kapouet/pouic/toto/pouet is
/tmp/www/pouic/toto/pouet).

  > Turn on or off directory listing.

  > Set a default file to answer if the request is a directory.

  > Execute CGI based on certain file extension (for example .php).

  > Make the route able to accept uploaded files and configure where they should
be saved.

  * Do you wonder what a CGI is? 

  * Because you won’t call the CGI directly, use the full path as PATH_INFO.

  * Just remember that, for chunked request, your server needs to unchunked
it and the CGI will expect EOF as end of the body.

  * Same things for the output of the CGI. If no content_length is returned
from the CGI, EOF will mark the end of the returned data.

  * Your program should call the CGI with the file requested as first argument.
  * The CGI should be run in the correct directory for relative path file access.
  * Your server should work with one CGI (php-CGI, Python, and so forth).

You must provide some configuration files and default basic files to test and demonstrate every feature works during evaluation.


***
# 요구사항별 세부 설정파일 문법정리
##  Choose the port and host of each ’server’.
`listen` directive
```
Syntax : listen port;
Default: listen 80;
Context: server
```
port 초깃값 80

## Setup the server_names or not.
`server_name` directive
```
Syntax : server_name name ...;
Default: server_name "";
Context: server
```
- 종류 : 정확히 일치하는 서버이름(exact name)

- server_name 지시자에 의한 server 선택 알고리즘
1. 정확히 일치하는 서버이름

## The first server for a host:port will be the default for this host:port (that means it will answer to all the requests that don’t belong to an other server).
listen 지시자에 의해 정의된 해당 host:port에 일치하는 첫 번째 가상서버가 기본서버로 정의됨.
## Setup default error pages.
`error pages` directive
```
Syntax : error_page code path;
         error_page path;
Default: —
Context: http, server, location
```
에러 페이지 경로설정.

코드 예시)
```
error_page var/www/html/errors;
error_page 404 /404error;
```
uri처리에서 오류 발생시 가장 마지막에 발생한 오류의 상태코드를 반환함.
## Limit client body size.
`client_max_body_size` directive
```
Syntax : client_max_body_size size;
Default: client_max_body_size 1000000;
Context: http, server, location
```
request내의 body size가 선언된 값보다 더 클 시에 413 (Request Entity Too Large) error를 반환함.
## Setup routes with one or multiple of the following rules/configuration (routes wont be using regexp):
`location` directive

```
Syntax : location uri { ... }
Default: —
Context: server, location
```
- 종류 :
 접두사문자열(prefix location)

- location 경로선택 알고리즘

> locations block들 중의 server block 내에 쓰여진 순서대로 경로 접두사문자열을 확인 후 가장 일치하는 접두사문자열을 선택

  1. 순서대로 모든 접두사문자열에 대한 uri 확인
  2. 가장 길게 일치하는 접두사문자열을 기억
### 1. Define a list of accepted HTTP methods for the route.
`limit_except` directive
```
Syntax : limit_except method ... 
Default: —
Context: location
```
- method 종류 : GET, HEAD, POST, PUT, DELETE, MKCOL, COPY, MOVE, OPTIONS, PROPFIND, PROPPATCH, LOCK, UNLOCK, PATCH

GET method 허용시 HEAD method도 같이 허용됨.

코드 예시)
```
limit_except GET POST;
```
### 2. Define a HTTP redirection.
`return` directive
```
Syntax : return code;
         return code URL;
         return URL;
Default: —
Context: server, location
```
비표준 444코드는 response 헤더 전송없이 바로 연결종료.

301, 302, 303, 307, 308 코드들에 대한 redirect uri 명시 가능.

### 3. Define a directory or a file from where the file should be searched (for example, if url /kapouet is rooted to /tmp/www, url /kapouet/pouic/toto/pouet is /tmp/www/pouic/toto/pouet).
`root` directive
```
Syntax : root path;
Default: root html;
Context: http, server, location
```

코드 예시)

```
location /image/ {
    root /data/w3;
}
```
root 지시자에 정의된 경로에 request내의 일치하는 해당 uri경로를 이어붙인 문자열로 해당 파일을 로컬 파일시스템에서 찾음. 

예) "/image/test.gif" request에 의한 응답으로 /data/w3/image/test.gif 파일이 보내짐.

### 4. Turn on or off directory listing.
`autoindex` directive
```
Syntax : autoindex on | off;
Default: autoindex off;
Context: http, server, location
```
request의 uri경로가 "/"로 끝나면 해당 경로의 디렉토리의 `index` 지시자에 등록된 파일이 존재하는지 확인 후 그렇지 않으면 autoindex값에 따라 디렉토리 목록을 반환함.
### 5. Set a default file to answer if the request is a directory.
`index` directive
```
Syntax : index file ...;
Default: index index.html;
Context: http, server, location
```
request의 uri경로가 "/"로 끝나면 해당 경로의 디렉토리의 index 지시자에의해 정의된 파일목록을 순서대로 확인하여 해당파일이 존재하면 그것을 전달함.

해당 파일이 존재하지 않으면 404 error를 기본값으로 반환함.
### 6. Execute CGI based on certain file extension (for example .php).
`cgi` directive
```
Syntax : cgi file_extension ...;
Default: —
Context: location
```
.php 확장자 FastCGI 사용.

`cgi_path` directive
```
Syntax : cgi_path path;
Default: —
Context: location
```
### 7. Make the route able to accept uploaded files and configure where they should be saved.
