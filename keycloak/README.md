# Keycloak 기본 설정 가이드

## 1. Realm 생성

Keycloak에서 Realm은 테넌트와 같은 개념으로, 애플리케이션과 사용자를 격리된 그룹으로 관리합니다. 초기에는 `master` realm만 존재하며, 이는 Keycloak 관리용으로만 사용해야 합니다.

**Realm 생성 단계:**

1. Keycloak Admin Console 접속
2. Current realm 옆의 "Create Realm" 클릭
3. Realm name에 `myrealm` 입력
4. Create 클릭

![](./images/add-realm.png)

## 2. 사용자 생성

새로 생성된 realm에는 사용자가 없으므로 테스트용 사용자를 생성합니다.

**사용자 생성 단계:**

1. `myrealm`에 있는지 확인
2. 좌측 메뉴에서 "Users" 클릭
3. "Create new user" 클릭
4. 폼 작성:
   - Username: `myuser`
   - First name: 임의의 이름
   - Last name: 임의의 성
5. Create 클릭

![](./images/add-user.png)

**비밀번호 설정:**

1. 상단 "Credentials" 탭 클릭
2. Set password 폼에 비밀번호 입력
3. "Temporary"를 Off로 설정 (첫 로그인 시 비밀번호 변경 불필요)

![](./images/set-password.png)

## 3. Account Console 로그인 테스트

1. Keycloak Account Console 접속
   - http://localhost:8080/realms/myrealm/account
2. `myuser`와 설정한 비밀번호로 로그인
3. 계정 관리 기능 확인 (프로필 수정, 2FA 설정 등)

![](./images/account-console.png)

## 4. 첫 번째 애플리케이션 보안 설정

애플리케이션을 Keycloak에 등록하여 보안을 적용합니다.

**클라이언트 생성:**

1. Keycloak Admin Console에서 `myrealm` 선택
2. "Clients" 클릭
3. "Create client" 클릭
4. 설정값:
   - Client type: `OpenID Connect`
   - Client ID: `myclient`

![](./images/add-client-1.png)

5. Next 클릭
6. "Standard flow" 활성화 확인 후 Next
7. Login settings 설정:
   - Valid redirect URIs: `https://www.keycloak.org/app/*`
   - Web origins: `https://www.keycloak.org`
8. Save 클릭

![](./images/add-client-2.png)

**테스트:**

1. https://www.keycloak.org/app/ 접속
2. "Save"로 기본 설정 사용
3. "Sign in"으로 인증 테스트

## 5. 운영 환경 고려사항

- PostgreSQL 등 운영용 데이터베이스로 전환
- SSL 인증서 설정
- 관리자 비밀번호를 보다 안전한 것으로 변경
