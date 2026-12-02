# 리소스 정리 체크리스트

실습이 끝난 뒤 실제로 정리한 순서입니다. 요금이 남지 않게 EC2를 먼저 종료하고, 볼륨과 탄력적 IP를 확인한 다음 VPC를 삭제했습니다.

기본 VPC와 기본 VPC에 딸린 default 보안 그룹은 AWS가 계정에 만들어 두는 것이라 지우지 않고 그대로 두었습니다.

---

- [x] **EC2 인스턴스 종료**
  - `B3-1-web`을 종료(삭제)한다.

- [x] **EBS 볼륨 확인**
  - 인스턴스를 종료한 뒤 볼륨 목록을 새로고침해서, 남은 볼륨이 없는지 확인한다.
  - 스크린샷: [screenshots/11-cleanup-ec2-ebs.png](screenshots/11-cleanup-ec2-ebs.png)
  - 참고: 종료 직후에는 목록에 잠깐 남아 있을 수 있다. 이번에 새로고침한 뒤에는 비어 있었다.

- [x] **탄력적 IP(EIP) 확인**
  - 할당해 둔 탄력적 IP가 없는지 확인한다. 이번 실습에서는 탄력적 IP를 쓰지 않았고, 목록은 비어 있었다.
  - 스크린샷: [screenshots/12-cleanup-eip.png](screenshots/12-cleanup-eip.png)

- [x] **VPC 삭제** (함께 지워지는 리소스 확인 후 삭제)
  - `B3-1-vpc`를 선택하고 작업 → VPC 삭제를 누른다.
  - 함께 삭제된 항목: 인터넷 게이트웨이 `B3-1-igw`, 라우팅 테이블 `B3-1-rtb-public`, 서브넷 `B3-1-subnet-public1-ap-northeast-2a`, 이 VPC의 기본(default) 보안 그룹.
  - 삭제 전 목록: [screenshots/13-cleanup-vpc-delete.png](screenshots/13-cleanup-vpc-delete.png)
  - 삭제 후 목록: [screenshots/14-cleanup-vpc-deleted.png](screenshots/14-cleanup-vpc-deleted.png)
  - 목록에 남은 이름 없는 VPC는 계정의 **기본 VPC**이다. 삭제하지 않는다.

- [x] **보안 그룹 확인**
  - `B3-1-web-sg`가 남아 있지 않은지 확인한다. VPC 삭제 목록에는 없었고, 확인 시점에는 이미 없었다.
  - 남은 것은 기본 VPC의 default 보안 그룹뿐이다. 그대로 둔다.
  - 스크린샷: [screenshots/15-cleanup-sg.png](screenshots/15-cleanup-sg.png)

## IAM 실습 정리

- [x] IAM 사용자 `B3-1-readonly` 삭제 (IAM 사용자 0개 확인)
  - 스크린샷: [screenshots/21-iam-user-delete.png](screenshots/21-iam-user-delete.png), [screenshots/22-iam-user-deleted.png](screenshots/22-iam-user-deleted.png)
