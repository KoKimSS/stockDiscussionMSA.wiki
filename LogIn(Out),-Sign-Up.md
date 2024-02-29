# 📌 **Login**

## ✔️ **로그인**
`1. 로그인 시 Client는 EMAIL, PW 를 보낸다.`

`2. USER MS의 SpringSecurity Filter 에서 인증을 한다.`

`3. 로그인 성공시 Response Header 에 JWT 토큰값을 보내준다.`
<br/>

# 📌 **LogOut**

## ✔️ **로그아웃**
`1. 로그아웃 시 Client는 Request Header 에 JWT 토큰값을 보낸다.`

`2. USER MS에서 사용자가 보낸 JWT 토큰을 Redis BlackList에 저장하게 된다.`

`3. GateWay에서 BlackList에 저장된 토큰으로 인증을 하려고 하면 인증을 해주지 않는다.`

<br/>

# 📌 Sign Up

## ✔️ 회원가입
`1. 회원가입은 이메일 인증을 기반으로 진행된다.`

`2. 중복된 이메일이 없는지 확인 후 받은 인증번호와 필요정보를 입력함으로서 회원가입을 완료하게 된다.`

`3. 만약 유효하지 않은 인증번호나 이메일을 입력하게 된다면 회원가입이 진행되지 않는다.`