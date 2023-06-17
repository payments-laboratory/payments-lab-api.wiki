<body class="article toc2 toc-left">
<div id="header">
<h1>Payments Lab</h1>
<div class="details">
<span id="revnumber">version 0.0.1</span>
</div>
<div id="toc" class="toc2">
<div id="toctitle">Table of Contents</div>
<ul class="sectlevel1">
<li><a href="#auth">Auth API</a>
<ul class="sectlevel2">
<li><a href="#_회원가입_api">회원가입 api</a>
<ul class="sectlevel3">
<li><a href="#_http_request">HTTP request</a></li>
<li><a href="#_http_response">HTTP response</a></li>
</ul>
</li>
<li><a href="#_회원가입_입력_에러_api">회원가입 입력 에러 api</a>
<ul class="sectlevel3">
<li><a href="#_http_response_2">HTTP response</a></li>
</ul>
</li>
<li><a href="#_회원가입_검증_api">회원가입 검증 api</a>
<ul class="sectlevel3">
<li><a href="#_http_request_2">HTTP request</a></li>
<li><a href="#_http_response_3">HTTP response</a></li>
</ul>
</li>
<li><a href="#_로그인_api">로그인 api</a>
<ul class="sectlevel3">
<li><a href="#_http_request_3">HTTP request</a></li>
<li><a href="#_http_response_4">HTTP response</a></li>
</ul>
</li>
<li><a href="#_로그인_에러_api">로그인 에러 api</a>
<ul class="sectlevel3">
<li><a href="#_http_request_4">HTTP request</a></li>
<li><a href="#_http_response_5">HTTP response</a></li>
</ul>
</li>
<li><a href="#_토큰_재발급_api">토큰 재발급 api</a>
<ul class="sectlevel3">
<li><a href="#_http_request_5">HTTP request</a></li>
<li><a href="#_http_response_6">HTTP response</a></li>
</ul>
</li>
<li><a href="#_회원_미등록_토큰_재발급_에러_api">회원 미등록 토큰 재발급 에러 api</a>
<ul class="sectlevel3">
<li><a href="#_http_response_7">HTTP response</a></li>
</ul>
</li>
<li><a href="#_만료된_토큰_재발급_에러_api">만료된 토큰 재발급 에러 api</a>
<ul class="sectlevel3">
<li><a href="#_http_response_8">HTTP response</a></li>
</ul>
</li>
</ul>
</li>
<li><a href="#payments">payment API</a>
<ul class="sectlevel2">
<li><a href="#_토스_키인_결제_api">토스 키인 결제 api</a>
<ul class="sectlevel3">
<li><a href="#_http_request_6">HTTP request</a></li>
<li><a href="#_http_response_9">HTTP response</a></li>
</ul>
</li>
<li><a href="#_토스_키인_결제_카드번호_오류_api">토스 키인 결제 카드번호 오류 api</a>
<ul class="sectlevel3">
<li><a href="#_http_request_7">HTTP request</a></li>
<li><a href="#_http_response_10">HTTP response</a></li>
</ul>
</li>
<li><a href="#_토스_키인_결제_사용자_계정별_결제_이력_조회_api">토스 키인 결제 사용자 계정별 결제 이력 조회 api</a>
<ul class="sectlevel3">
<li><a href="#_http_request_8">HTTP request</a></li>
<li><a href="#_http_response_11">HTTP response</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>
<div id="content">
<div class="sect1">
<h2 id="auth"><a class="link" href="#auth">Auth API</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_회원가입_api"><a class="link" href="#_회원가입_api">회원가입 api</a></h3>
<div class="sect3">
<h4 id="_http_request"><a class="link" href="#_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">POST /api/v1/auth/register HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Content-Length: 92
Host: localhost:8080

{
  "email" : "hello@gmail.com",
  "password" : "qwer1234",
  "username" : "helloUsername"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>email</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 등록을 하고 싶은 email 주소</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>password</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 등록을 하고 싶은 password.
 - 문자의 종류 2가지 이하일 경우 최소 10자 이상 50자 이하
- 문자의 종류 3가지 이상일 경우 최소 8자 이상 50자 이하</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>username</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 등록을 하고 싶은 username</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response"><a class="link" href="#_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_회원가입_입력_에러_api"><a class="link" href="#_회원가입_입력_에러_api">회원가입 입력 에러 api</a></h3>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">POST /api/v1/auth/register HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Content-Length: 91
Host: localhost:8080

{
  "email" : "hellogmail.com",
  "password" : "qwer1234",
  "username" : "helloUsername"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>email</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 등록을 하고 싶은 email 주소</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>password</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 등록을 하고 싶은 password.
 - 문자의 종류 2가지 이하일 경우 최소 10자 이상 50자 이하
- 문자의 종류 3가지 이상일 경우 최소 8자 이상 50자 이하</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>username</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 등록을 하고 싶은 username</p></td>
</tr>
</tbody>
</table>
<div class="sect3">
<h4 id="_http_response_2"><a class="link" href="#_http_response_2">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 400 Bad Request
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 131

{
  "isSuccess" : false,
  "body" : {
    "code" : "INVALID_INPUT",
    "message" : "잘못된 값을 입력하셨습니다."
  }
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_회원가입_검증_api"><a class="link" href="#_회원가입_검증_api">회원가입 검증 api</a></h3>
<div class="sect3">
<h4 id="_http_request_2"><a class="link" href="#_http_request_2">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">GET /api/v1/auth/confirm HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Content-Length: 86
Host: localhost:8080

{
  "token" : "7963a7f3-8a98-4171-8766-3c1ffdaac195",
  "email" : "hello2@gmail.com"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>token</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 등록 검증에 필요한 이메일 검증 token 키</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>email</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 등록 검증에 필요한 이메일 주소</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_3"><a class="link" href="#_http_response_3">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 303 See Other
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Location: http://localhost:3000/login
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_로그인_api"><a class="link" href="#_로그인_api">로그인 api</a></h3>
<div class="sect3">
<h4 id="_http_request_3"><a class="link" href="#_http_request_3">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">POST /api/v1/auth/login HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Content-Length: 62
Host: localhost:8080

{
  "email" : "hello3@gmail.com",
  "password" : "qqqwww123"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>email</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">로그인을 시도하고자 하는 사용자의 email</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>password</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">로그인을 시도하고자 하는 사용자의 password</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_4"><a class="link" href="#_http_response_4">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 572

{
  "isSuccess" : true,
  "body" : {
    "accessToken" : "eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9VU0VSIl0sImVtYWlsIjoiaGVsbG8zQGdtYWlsLmNvbSIsImlzcyI6InBheW1lbnRzbGFiIiwiaWF0IjoxNjg3MDA4NjkwLCJleHAiOjE2ODcwMTA0OTB9.bfMsfv4nG4QUlkXQWnW-JftldQ-n7ev8QbLIVC3N7ck",
    "refreshToken" : "eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9SRUZSRVNIX1RPS0VOIl0sImVtYWlsIjoiaGVsbG8zQGdtYWlsLmNvbSIsImlzcyI6InBheW1lbnRzbGFiIiwianRpIjoiMzkyM2RjMTEtNmI3OC00MDU1LTk4YjQtMjA3OGRhMTMxYzVkIiwiaWF0IjoxNjg3MDA4NjkwLCJleHAiOjE2ODc2MTM0OTB9.2iU4Fc08CmVGeJHdv9yWXSKXVMBN_7khnhVJP-yEvSU"
  }
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_로그인_에러_api"><a class="link" href="#_로그인_에러_api">로그인 에러 api</a></h3>
<div class="sect3">
<h4 id="_http_request_4"><a class="link" href="#_http_request_4">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">POST /api/v1/auth/login HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Content-Length: 70
Host: localhost:8080

{
  "email" : "invalid@gmail.com",
  "password" : "wrongpassword123"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>email</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">로그인을 시도하고자 하는 사용자의 email</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>password</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">로그인을 시도하고자 하는 사용자의 password</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_5"><a class="link" href="#_http_response_5">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 400 Bad Request
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 141

{
  "isSuccess" : false,
  "body" : {
    "code" : "PASSWORD_NOT_MATCHED",
    "message" : "비밀번호가 일치하지 않습니다."
  }
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_토큰_재발급_api"><a class="link" href="#_토큰_재발급_api">토큰 재발급 api</a></h3>
<div class="sect3">
<h4 id="_http_request_5"><a class="link" href="#_http_request_5">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">POST /api/v1/auth/reIssuance HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9SRUZSRVNIX1RPS0VOIl0sImVtYWlsIjoiaGVsbG80QGdtYWlsLmNvbSIsImlzcyI6InBheW1lbnRzbGFiIiwianRpIjoiZDgxZjA2MzAtZWU0NS00NmM5LTkwNTctZjhmNDU4ODc5ZGJkIiwiaWF0IjoxNjg3MDA4NjkwLCJleHAiOjE2ODc2MTM0OTB9.QR6BR9Uw7Qe9ljiusmT4mYE4j2oAFzapfcAfyLjtIoo
Host: localhost:8080</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Authorization</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">재발급 하고자 하는 대상의 리프레시 토큰 값</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_6"><a class="link" href="#_http_response_6">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 572

{
  "isSuccess" : true,
  "body" : {
    "accessToken" : "eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9VU0VSIl0sImVtYWlsIjoiaGVsbG80QGdtYWlsLmNvbSIsImlzcyI6InBheW1lbnRzbGFiIiwiaWF0IjoxNjg3MDA4NjkwLCJleHAiOjE2ODcwMTA0OTB9.2QxjbHW21F7wuywonAOEf_BVi2uktLFSBLA_Z5NmMwc",
    "refreshToken" : "eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9SRUZSRVNIX1RPS0VOIl0sImVtYWlsIjoiaGVsbG80QGdtYWlsLmNvbSIsImlzcyI6InBheW1lbnRzbGFiIiwianRpIjoiOTYzZGFlNTItZWI5Mi00NzAwLWJhZWItYjMwNmFjZTNiZmQ2IiwiaWF0IjoxNjg3MDA4NjkwLCJleHAiOjE2ODc2MTM0OTB9.Za58wExrX_ZIeyqR2LiFKxd4PhifcoSpS7NMVxalGm0"
  }
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_회원_미등록_토큰_재발급_에러_api"><a class="link" href="#_회원_미등록_토큰_재발급_에러_api">회원 미등록 토큰 재발급 에러 api</a></h3>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">POST /api/v1/auth/reIssuance HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9SRUZSRVNIX1RPS0VOIl0sImVtYWlsIjoibm91c2VyMTIzQGdtYWlsLmNvbSIsImlzcyI6InBheW1lbnRzbGFiIiwianRpIjoiM2Y1M2JjZTctMGVkOC00MGM2LWIxZmItMDJiNDBlZmNkYTRhIiwiaWF0IjoxNjg3MDA4NjkwLCJleHAiOjE2ODc2MTM0OTB9.EuSYEk2JrnKEf8gKK0wn2x1MkqL_tIDtvrFgNst1iOY
Host: localhost:8080</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Authorization</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">재발급 하고자 하는 대상의 리프레시 토큰 값</p></td>
</tr>
</tbody>
</table>
<div class="sect3">
<h4 id="_http_response_7"><a class="link" href="#_http_response_7">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 401 Unauthorized
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json; charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 118

{
  "isSuccess" : false,
  "body" : {
    "code" : "INVALID_TOKEN",
    "message" : "잘못된 토큰입니다."
  }
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_만료된_토큰_재발급_에러_api"><a class="link" href="#_만료된_토큰_재발급_에러_api">만료된 토큰 재발급 에러 api</a></h3>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">POST /api/v1/auth/reIssuance HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9VU0VSIl0sImVtYWlsIjoiaGVsbG9AZ21haWwuY29tIiwiaXNzIjoicGF5bWVudHNsYWIiLCJpYXQiOjE2ODUyODA3OTcsImV4cCI6MTY4NTI4MjU5N30.t9-Qb27MxTleqWVzfqyBouFg7LWndt67WW7Eoi-WXzM
Host: localhost:8080</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Authorization</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">재발급 하고자 하는 대상의 리프레시 토큰 값</p></td>
</tr>
</tbody>
</table>
<div class="sect3">
<h4 id="_http_response_8"><a class="link" href="#_http_response_8">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 400 Bad Request
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json; charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 125

{
  "isSuccess" : false,
  "body" : {
    "code" : "TOKEN_EXPIRED",
    "message" : "이미 만료된 토큰입니다."
  }
}</code></pre>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="payments"><a class="link" href="#payments">payment API</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_토스_키인_결제_api"><a class="link" href="#_토스_키인_결제_api">토스 키인 결제 api</a></h3>
<div class="sect3">
<h4 id="_http_request_6"><a class="link" href="#_http_request_6">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">POST /api/v1/toss-payments/key-in HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9VU0VSIl0sImVtYWlsIjoia2V5SW5UZXN0QGdtYWlsLmNvbSIsImlzcyI6InBheW1lbnRzbGFiIiwiaWF0IjoxNjg3MDA4NjkxLCJleHAiOjE2ODcwMTA0OTF9.iDC_olaCYQrPEm9GcMw7uALIxHXtJTHeSqZjmIt9P5U
Content-Length: 229
Host: localhost:8080

{
  "amount" : 10000,
  "orderName" : "테스트 주문 상품",
  "cardNumber" : "4333243211232998",
  "cardExpirationYear" : "24",
  "cardExpirationMonth" : "09",
  "cardPassword" : "12",
  "customerIdentityNumber" : "991212"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>amount</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">주문 상품의 가격</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>orderName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">주문 상품 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>cardNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결제 카드의 카드번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>cardExpirationYear</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결제 카드의 만료 년도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>cardExpirationMonth</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결제 카드의 만료 월</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>cardPassword</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결제 카드 비밀번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>customerIdentityNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카드 소유자의 주민등록번호 앞자리 6</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_9"><a class="link" href="#_http_response_9">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_토스_키인_결제_카드번호_오류_api"><a class="link" href="#_토스_키인_결제_카드번호_오류_api">토스 키인 결제 카드번호 오류 api</a></h3>
<div class="sect3">
<h4 id="_http_request_7"><a class="link" href="#_http_request_7">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">POST /api/v1/toss-payments/key-in HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9VU0VSIl0sImVtYWlsIjoia2V5SW5DYXJkTnVtVGVzdEBnbWFpbC5jb20iLCJpc3MiOiJwYXltZW50c2xhYiIsImlhdCI6MTY4NzAwODY5MSwiZXhwIjoxNjg3MDEwNDkxfQ.xb3ZVV7Ci9vsGXZpRHyxy1oJQwshhJPR9Kcd8ujyqIM
Content-Length: 227
Host: localhost:8080

{
  "amount" : 10000,
  "orderName" : "테스트 주문 상품",
  "cardNumber" : "433....2342345",
  "cardExpirationYear" : "24",
  "cardExpirationMonth" : "09",
  "cardPassword" : "12",
  "customerIdentityNumber" : "991212"
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>amount</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">주문 상품의 가격</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>orderName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">주문 상품 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>cardNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결제 카드의 카드번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>cardExpirationYear</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결제 카드의 만료 년도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>cardExpirationMonth</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결제 카드의 만료 월</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>cardPassword</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결제 카드 비밀번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>customerIdentityNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카드 소유자의 주민등록번호 앞자리 6</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_10"><a class="link" href="#_http_response_10">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 400 Bad Request
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 140

{
  "isSuccess" : false,
  "body" : {
    "code" : "INVALID_CARD_NUMBER",
    "message" : "카드번호를 다시 확인해주세요."
  }
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_토스_키인_결제_사용자_계정별_결제_이력_조회_api"><a class="link" href="#_토스_키인_결제_사용자_계정별_결제_이력_조회_api">토스 키인 결제 사용자 계정별 결제 이력 조회 api</a></h3>
<div class="sect3">
<h4 id="_http_request_8"><a class="link" href="#_http_request_8">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">GET /api/v1/toss-payments?pageNum=0&amp;pageSize=6 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzY29wZXMiOlsiUk9MRV9VU0VSIl0sImVtYWlsIjoicmVhZEhpc3Rvcmllc1Rlc3RAZ21haWwuY29tIiwiaXNzIjoicGF5bWVudHNsYWIiLCJpYXQiOjE2ODcwMDg2OTEsImV4cCI6MTY4NzAxMDQ5MX0.rSsiBttNmrGnkSJqnvJwHA05y3st7a5HKR0EreKCZug
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_11"><a class="link" href="#_http_response_11">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlight nowrap"><code class="language-http" data-lang="http">HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 224

{
  "isSuccess" : true,
  "body" : [ {
    "orderId" : "ord_202306172137299642490491",
    "orderName" : "테스트결제",
    "amount" : 10000,
    "status" : "DONE",
    "approvedAt" : "2023-06-17T22:31:31.073328"
  } ]
}</code></pre>
</div>
</div>
</div>
</div>
</div>
</div>
</div>
<div id="footer">
<div id="footer-text">
Version 0.0.1<br>
Last updated 2023-05-17 13:41:26 +0900
</div>
</div>
</body>