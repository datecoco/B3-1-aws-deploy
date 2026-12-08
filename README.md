# ☁️ AWS VPC + EC2 웹서버 배포 (B3-1)

---

## 🔗 배포 주소

실습 당시 주소: [http://52.79.189.169](http://52.79.189.169)

> 실습이 끝난 뒤 VPC, EC2 등 AWS 리소스를 삭제해서, 지금은 이 주소로 접속되지 않습니다.

---

## ✨ 기능 목록

| 기능 | 설명 |
|---|---|
| VPC 네트워크 | `B3-1-vpc`, `10.0.0.0/16` 전용 네트워크 |
| 가용 영역(AZ) | `ap-northeast-2a` (서울 리전 안의 실제 데이터센터, 물리) |
| 퍼블릭 서브넷 | `B3-1-subnet-public1-ap-northeast-2a`, `10.0.0.0/20` (위 AZ 안에 만든 주소 칸, 소프트웨어) |
| 인터넷 연결 | 인터넷 게이트웨이 `B3-1-igw` + 라우팅 테이블 `B3-1-rtb-public` (`0.0.0.0/0 → IGW`) |
| 접근 제어 | 보안 그룹 `B3-1-web-sg` — HTTP `80`은 `0.0.0.0/0`, SSH `22`는 내 IP `/32`만 허용 |
| 웹 서버 | EC2 (인스턴스) `B3-1-web` (`t3.micro`, Ubuntu)에서 Nginx가 `index.html` 페이지를 응답 |
| 권한 관리 (IAM) | IAM 사용자 `B3-1-readonly`에 `AmazonEC2ReadOnlyAccess`만 부여 — EC2 조회는 되고 생성은 거부됨을 확인 후 삭제 |

---

## 🛠 사용 기술

- AWS (리전: 서울 `ap-northeast-2`)
  - VPC, 서브넷, 인터넷 게이트웨이, 라우팅 테이블, 보안 그룹, EC2, 키 페어
- Ubuntu `26.04.1 LTS` (EC2 인스턴스 OS)
- Nginx (웹 서버 프로그램)
- HTML (`/var/www/html/index.html`)

실습에 쓴 값:

| 항목 | 값 |
|---|---|
| VPC | `B3-1-vpc`, `10.0.0.0/16` |
| 가용 영역(AZ) | `ap-northeast-2a` (서울 리전 안의 실제 데이터센터, 물리) |
| 서브넷 | `10.0.0.0/20` (위 AZ 안에 만든 주소 칸, 소프트웨어) |
| 인터넷 게이트웨이 | `B3-1-igw` |
| 라우팅 테이블 | `B3-1-rtb-public`, `0.0.0.0/0 → IGW` |
| 보안 그룹 | `B3-1-web-sg` — `22`=내 IP `/32`, `80`=`0.0.0.0/0` |
| EC2 (인스턴스) | `B3-1-web`, `t3.micro`, Ubuntu, 퍼블릭 IP `52.79.189.169`, 프라이빗 IP `10.0.13.173` |
| 키 페어 | `B3-1-key.pem` |
| 웹 | Nginx, `index.html` 제목: `B3-1 첫 웹서버 🚀` |

---

## 📁 파일 구조

```
B3-1-aws-deploy/
├── README.md
└── docs/
    ├── architecture.png      # 구성도
    ├── architecture.md       # 구성도 설명
    ├── troubleshooting.md    # 트러블슈팅
    ├── cleanup-checklist.md  # 리소스 정리 체크리스트
    └── screenshots/          # 실습·정리 스크린샷
```

---

## 📚 주요 학습 내용

- **EC2와 인스턴스** : EC2는 가상 서버를 빌려 주는 서비스이고, 인스턴스는 그 안에서 실제로 돌아가는 서버 한 대이다. 이번 실습의 서버 이름은 `B3-1-web`이다.
- **Ubuntu / Nginx / index.html** : Ubuntu는 인스턴스에 설치한 운영체제, Nginx는 웹 페이지를 보내 주는 프로그램, `index.html`은 브라우저에 보여 줄 페이지 내용이다.
- **인터넷 게이트웨이(IGW)** : VPC와 인터넷 사이의 문이다. 문은 열리기만 하고, 누가 들어올지는 거르지 않는다.
- **보안 그룹(SG)** : 필터다. 이번 실습에서는 HTTP `80`은 모두 통과시키고, SSH `22`는 내 IP `/32`만 통과시켰다.
- **라우팅 테이블** : 패킷이 갈 길을 알려 주는 길 안내판이다. `0.0.0.0/0 → IGW`는 "인터넷으로 가는 트래픽은 인터넷 게이트웨이로 보낸다"는 뜻이다.
- **퍼블릭 IP와 프라이빗 IP** : 퍼블릭 IP(`52.79.189.169`)는 인터넷에서 서버를 찾을 때 쓰는 주소이고, 프라이빗 IP(`10.0.13.173`)는 VPC 안에서만 통하는 주소이다. 브라우저에 퍼블릭 IP를 치면 사이트가 열렸다.
- **키 페어** : 자물쇠와 열쇠 한 쌍이다. 공개 키는 서버에 걸린 자물쇠이고, 맥북의 비밀 키(`B3-1-key.pem`)가 그 자물쇠를 여는 열쇠이다. SSH 접속에 사용했다.
- **가용 영역(AZ)** : 리전 안의 분리된 구역이다. 이번 서브넷은 `ap-northeast-2a`에 두었다.
- **서브넷과 가용 영역** : 서브넷은 소프트웨어로 정한 주소 칸이고, 만들 때 AZ 하나를 골라 그 안에 둔다.
- **IAM과 보안 그룹** : 보안 그룹은 네트워크로 누가 서버에 들어올지 거르는 필터이고, IAM은 AWS 계정 안에서 누가 어떤 작업을 할 수 있는지 정하는 권한이다. 읽기 전용 사용자로 로그인하니 EC2 목록은 보였지만 키 페어 생성은 `not authorized to perform: ec2:CreateKeyPair` 오류로 막혔다.

---

## 🔄 처리 흐름

![B3-1 아키텍처 구성도](docs/architecture.png)

[📐 구성도 설명 보기](docs/architecture.md)

[🧮 서브넷 설명 보기](docs/subnet.md)

```
[브라우저]  http://52.79.189.169
    → 인터넷 게이트웨이 (문, 거르지 않음)
    → 라우팅 테이블 (0.0.0.0/0 → IGW, 길 안내)
    → 퍼블릭 서브넷 10.0.0.0/20
    → 보안 그룹 (필터: 80은 모두 허용)
    → EC2 (인스턴스) B3-1-web 의 Nginx가 index.html 응답

[맥북 SSH]  키 페어 B3-1-key.pem, 내 IP만
    → 같은 인터넷 게이트웨이
    → 보안 그룹 (필터: 22는 내 IP /32만 허용)
    → EC2 관리
```

---

## 📸 실행 화면

### 🔗 네트워크 만들기

| 구분 | 스크린샷 |
|:---:|:---:|
| VPC 생성 | [📷 VPC 화면 보기](docs/screenshots/01-vpc.png) |
| 퍼블릭 서브넷 | [📷 서브넷 화면 보기](docs/screenshots/02-subnet.png) |
| 인터넷 게이트웨이 | [📷 인터넷 게이트웨이 화면 보기](docs/screenshots/03-igw.png) |
| 라우팅 테이블 | [📷 라우팅 테이블 화면 보기](docs/screenshots/04-route-table.png) |
| 보안 그룹 | [📷 보안 그룹 화면 보기](docs/screenshots/05-security-group.png) |

### 🔗 서버 띄우기

| 구분 | 스크린샷 |
|:---:|:---:|
| EC2 실행 중 | [📷 EC2 화면 보기](docs/screenshots/06-ec2-running.png) |
| SSH 접속 | [📷 SSH 접속 화면 보기](docs/screenshots/07-ssh.png) |
| Nginx 실행 | [📷 Nginx 실행 화면 보기](docs/screenshots/08-nginx-running.png) |
| Nginx 기본 페이지 | [📷 기본 페이지 화면 보기](docs/screenshots/09-browser.png) |
| 한글 깨짐 (트러블슈팅) | [📷 한글 깨짐 화면 보기](docs/screenshots/troubleshoot-encoding.png) |
| 내 페이지 | [📷 내 페이지 화면 보기](docs/screenshots/10-my-page.png) |

### 🔗 리소스 정리

| 구분 | 스크린샷 |
|:---:|:---:|
| EBS 볼륨 확인 | [📷 EBS 볼륨 화면 보기](docs/screenshots/11-cleanup-ec2-ebs.png) |
| 탄력적 IP 확인 | [📷 탄력적 IP 화면 보기](docs/screenshots/12-cleanup-eip.png) |
| VPC 삭제 전 목록 | [📷 VPC 삭제 전 화면 보기](docs/screenshots/13-cleanup-vpc-delete.png) |
| VPC 삭제 완료 | [📷 VPC 삭제 완료 화면 보기](docs/screenshots/14-cleanup-vpc-deleted.png) |
| 보안 그룹 확인 | [📷 보안 그룹 정리 화면 보기](docs/screenshots/15-cleanup-sg.png) |

### 🔗 IAM 권한 실습

| 구분 | 스크린샷 |
|:---:|:---:|
| IAM 사용자 생성 | [📷 사용자 생성 화면 보기](docs/screenshots/16-iam-user-create.png) |
| 정책 연결 | [📷 정책 연결 화면 보기](docs/screenshots/17-iam-policy.png) |
| 사용자 생성 완료 | [📷 생성 완료 화면 보기](docs/screenshots/18-iam-user-created.png) |
| IAM 사용자로 EC2 조회 | [📷 EC2 조회 화면 보기](docs/screenshots/19-iam-login-ec2.png) |
| 키 페어 생성 거부 | [📷 권한 거부 화면 보기](docs/screenshots/20-iam-denied.png) |
| 사용자 삭제 확인 | [📷 삭제 확인 화면 보기](docs/screenshots/21-iam-user-delete.png) |
| 사용자 삭제 완료 | [📷 삭제 완료 화면 보기](docs/screenshots/22-iam-user-deleted.png) |

[🛠️ 인코딩 문제 해결 과정 보기](docs/troubleshooting.md)

[🧹 리소스 정리 체크리스트 보기](docs/cleanup-checklist.md)

---

## ▶️ 실행 방법

이번 실습은 AWS 콘솔에서 네트워크와 서버를 만들고, SSH로 들어가 Nginx를 띄우는 방식이었습니다. 리소스는 실습 후 삭제해서, 아래 주소로는 지금 접속되지 않습니다.

1. AWS 콘솔에서 리전을 **서울(`ap-northeast-2`)**로 맞춘다.
2. VPC, 퍼블릭 서브넷, 인터넷 게이트웨이, 라우팅 테이블, 보안 그룹을 위 표의 값으로 만든다.
3. 키 페어(`B3-1-key.pem`)를 만들고, Ubuntu `t3.micro` 인스턴스 `B3-1-web`을 실행한다.
4. 맥북에서 권한을 맞춘 뒤 SSH로 접속한다.

```bash
chmod 400 ~/Downloads/B3-1-key.pem
ssh -i ~/Downloads/B3-1-key.pem ubuntu@52.79.189.169
```

5. Nginx를 설치하고, `systemctl status nginx --pager`로 `active (running)`인지 확인한다.
6. `/var/www/html/index.html`에 페이지를 작성한다. 한글·이모지를 쓰려면 `<meta charset="UTF-8">`를 넣는다.

```bash
echo '<!DOCTYPE html><html lang="ko"><head><meta charset="UTF-8"><title>B3-1</title></head><body><h1>B3-1 첫 웹서버 🚀</h1><p>AWS VPC + EC2 + Nginx로 배포했어요.</p></body></html>' | sudo tee /var/www/html/index.html
```

7. 브라우저에서 `http://퍼블릭IP`로 접속해 페이지를 확인한다.
