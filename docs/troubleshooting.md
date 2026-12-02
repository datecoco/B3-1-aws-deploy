# 트러블슈팅

실습 중에 실제로 겪은 문제와, 같은 설정을 쓸 때 알아 둘 점을 적었습니다. 확인하지 않은 내용은 넣지 않았습니다.

---

## 1. 한글·이모지가 깨져 보임

**스크린샷:** [screenshots/troubleshoot-encoding.png](screenshots/troubleshoot-encoding.png)

### 증상

브라우저에서 `http://52.79.189.169`를 열었을 때, 의도한 제목 `B3-1 경내의 첫 웹서버 🚀`와 본문 `AWS VPC + EC2 + Nginx로 배포했어요.`가 깨져 보였다. 한글과 이모지 자리가 다른 한자나 ◆로 표시되었다.

그 전에 같은 주소에서는 Nginx 기본 환영 페이지(`Welcome to nginx!`)가 정상적으로 보였고([screenshots/09-browser.png](screenshots/09-browser.png)), 문제는 한글·이모지가 들어간 페이지를 올린 뒤에 생겼다.

### 원인

`index.html`에 문자 집합을 알려 주는 `<meta charset="UTF-8">`가 없어서, 브라우저가 한글과 이모지 인코딩을 잘못 해석했다.

### 해결

`<meta charset="UTF-8">`를 넣은 HTML로 `/var/www/html/index.html`을 다시 저장했다.

```bash
echo '<!DOCTYPE html><html lang="ko"><head><meta charset="UTF-8"><title>B3-1</title></head><body><h1>B3-1 경내의 첫 웹서버 🚀</h1><p>AWS VPC + EC2 + Nginx로 배포했어요.</p></body></html>' | sudo tee /var/www/html/index.html
```

이후 같은 주소에서 제목과 본문이 정상적으로 표시되었다. ([screenshots/10-my-page.png](screenshots/10-my-page.png))

---

## 2. 내 IP가 바뀌면 SSH(22)가 막힐 수 있음

이번 실습에서 보안 그룹 `B3-1-web-sg`의 SSH(22) 인바운드는 **내 공인 IP `/32`만** 열어 두었다. HTTP(80)와 달리, 허용된 IP가 아니면 SSH 접속이 되지 않는다.

집·카페처럼 네트워크가 바뀌면 공인 IP도 바뀌는 경우가 있다. 그때는 예전에 열어 둔 IP로는 SSH가 막힌다. 보안 그룹 인바운드 규칙에서 SSH(22)의 소스를 **지금 내 공인 IP `/32`**로 다시 바꾸면 된다.

이 메모는 실습 설정(22번은 내 IP만 허용)에서 따라오는 내용이다. 실습 중에 IP가 바뀌어 접속이 막힌 사례를 이 문서에 적지는 않았다.
