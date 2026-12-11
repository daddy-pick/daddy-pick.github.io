# 아빠의 추천템 (daddy-links)

`daddy.up.railway.app`(ShortsForge)에 있던 알리 · 쿠팡 제휴 상품 목록을 **서버비 0원**인 GitHub Pages로 옮긴 정적 사이트입니다.

| 채널 | 주소 | 상품 |
|---|---|---|
| 아빠의 영수증 (알리) | https://hswstar83.github.io/daddy-links/ali/ | 155개 |
| 아빠의로켓템 (쿠팡) | https://hswstar83.github.io/daddy-links/coupang/ | 48개 |
| 채널 선택 | https://hswstar83.github.io/daddy-links/ | — |

## 구조

```
index.html            채널 선택 화면
ali/index.html        「아빠의 영수증」 번호 검색 · 구매 링크
coupang/index.html    「아빠의로켓템」 번호 검색 · 구매 링크
data/ali.json         알리 상품 데이터 (155개)
data/coupang.json     쿠팡 상품 데이터 (48개)
img/ali/…             상품 이미지 (상품별 1장, 480px JPEG)
img/coupang/…
```

## 새 상품 추가하는 법

1. 상품 이미지를 `img/ali/`(또는 `img/coupang/`)에 `코드.jpg`로 넣습니다.
2. `data/ali.json`의 `items` 배열 **맨 앞**에 한 줄 추가합니다.

```json
{
  "n": 157,
  "title": "짧은 상품명",
  "full": "상품 전체 이름",
  "price": "₩9,900",
  "img": "img/ali/abcd12.jpg",
  "buy": "https://s.click.aliexpress.com/e/_XXXXXXX",
  "code": "abcd12",
  "status": "published"
}
```

- `n` — 영상에 노출되는 상품 번호 (없으면 `null` → 화면에 `NEW` 배지)
- `buy` — 클릭하면 이동하는 **최종 제휴 링크** (예전 `/go/` 주소가 아니라 `s.click.aliexpress.com` / `link.coupang.com` 주소)
- `price` — 비우면 "가격은 판매처에서 확인"으로 표시

3. 커밋 후 푸시하면 1~2분 안에 반영됩니다.

```bash
git add .
git commit -m "상품 157번 추가"
git push
```

## 주의

- 페이지의 구매 버튼은 옛 서버(`daddy.up.railway.app/go/…`)를 거치지 않고 제휴 링크로 바로 이동합니다. Railway를 정지해도 링크는 그대로 동작합니다.
- 공정위 문구(알리 어필리에이트 / 쿠팡 파트너스)는 각 페이지 하단에 고정으로 들어가 있습니다. 문구를 지우지 마세요.
