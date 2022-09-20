# 지시자 종류
* simple directive

* block directive(context) : http, server, location
# Directive
## 1. 사용 지시자 목록 (초깃값)
### ngx_http_core_module
`client_max_body_size` (1000000) 

`error_page` ("")

`http` 

`keepalive_timeout` (75)

`limit_except` 

`listen` (80) 

`location` 

`root` (html)

`server` 

`server_name` ("")

`cgi`

`cgi_path`

### ngx_http_autoindex_module
`autoindex` (off)
### ngx_http_index_module
`index` (index.html)
### ngx_http_rewrite_module
`return` 

## 2. 중복 가능x 지시자 목록
`http`
## 3. 중복 가능 지시자 목록
`server` `location`
## 4. 필수지시자 목록
`http` `server`
## 5. 선택 알고리즘 사용 지시자 목록
`server` `location`
### - server 선택에 사용되는 지시자 목록
`listen` `server_name` 
## 6. 매개변수를 여러 개 받을 수 있는 지시자 목록
`server_name` `limit_except` `index` `return` `error_page`
***
# Context(block directive)
## 1. 각 context별로 포함될 수 있는 지시자 목록
### - http context가 포함할 수 있는 지시자 목록
`client_max_body_size` `error_page` `keepalive_timeout` `root` `server` `autoindex` `index`  
### - server context가 포함할 수 있는 지시자 목록
`client_max_body_size` `error_page` `keepalive_timeout` `listen` `location` `root` `server_name` `autoindex` `index` `return` 
### - location context가 포함할 수 있는 지시자 목록
`client_max_body_size` `error_page` `keepalive_timeout` `limit_except` `location` `root` `autoindex` `index` `return` `cgi` `cgi_path`
## 2. 하나의 context에만 포함될 수 있는 지시자 목록
### - http context에서만 사용하는 지시자 목록
`server`
### - server context에서만 사용하는 지시자 목록
`listen` `server_name` 
### - location context에서만 사용하는 지시자 목록
`limit_except` `cgi` `cgi_path`
## 3. 각 context에 포함되면 안되는 지시자 목록
### - http context가 포함할 수 없는 지시자 목록
`http` `listen` `location` `server_name` `return` `limit_except` `cgi` `cgi_path`
### - server context가 포함할 수 없는 지시자 목록
`http` `server` `limit_except` `cgi` `cgi_path`
### - location context가 포함할 수 없는 지시자 목록
`http` `server` `location` `listen` `server_name` 
## 4. 모든 context에 포함되는 지시자 목록
`client_max_body_size` `error_page` `keepalive_timeout` `root` `autoindex` `index`  


***
추가적으로 고려해야 할 지시자 : redirection관련

