## 개요 
- 메인, 국, 밑반찬 리퀘스트 및 리스폰스 형식 가이드 

## 메인
<details markdown="1">
<summary>전체 조회</summary>

### 전체 조회 
- 리퀘스트 

```
GET : http://15.164.33.98/api/sidedish/main
``` 

- 리스폰스 

```
{
    "statusCode": "Ok",
    "body": [
        {
            "detail_hash": "1",
            "image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
            "alt": "[미노리키친] 규동 250g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[미노리키친] 규동 250g",
            "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
            "n_price": "6,500",
            "s_price": "7,000원",
            "badge": [
                "이벤트특가"
            ]
        },
 
       중략 ... 
'
        {
            "detail_hash": "8",
            "image": "http://public.codesquad.kr/jk/storeapp/data/bc3b777115e8377a48c7bd762fe5fdc9.jpg",
            "alt": "[빅마마의밥친구] 비빔오징어 150g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[빅마마의밥친구] 비빔오징어 150g",
            "description": "달콤한 신야초발효액이 포인트!",
            "n_price": null,
            "s_price": "5,000원",
            "badge": []
        }
    ]
}
```

</details>

<details markdown="1">
<summary>1건 조회</summary>

### 1건 조회 

- 리퀘스트 

```
GET : http://15.164.33.98/api/sidedish/main/{id}

ex) http://15.164.33.98/api/sidedish/main/1
``` 

- 리스폰스 

```
{
    "detail_hash": "1",
    "image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
    "alt": "[미노리키친] 규동 250g",
    "delivery_type": [
        "새벽배송",
        "전국택배"
    ],
    "title": "[미노리키친] 규동 250g",
    "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
    "n_price": "6,500",
    "s_price": "7,000원",
    "badge": [
        "이벤트특가"
    ]
}
```

</details>

## 국 

<details markdown="1">
<summary>전체 조회</summary>

### 전체 조회 

- 리퀘스트 

```
GET : http://15.164.33.98/api/sidedish/soup
```

- 리스폰스 

```
{
    "statusCode": "Ok",
    "body": [
        {
            "detail_hash": "9",
            "image": "http://public.codesquad.kr/jk/storeapp/data/d1fccf125f0a78113d0e06cb888f2e74.jpg",
            "alt": "[수하동] 특곰탕 850g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[수하동] 특곰탕 850g",
            "description": "100% 한우양지로 끓여낸 70년전통의 서울식곰탕",
            "n_price": "15,000",
            "s_price": "14,200원",
            "badge": [
                "이벤트특가"
            ]
        },

        중략 ..

        {
            "detail_hash": "16",
            "image": "http://public.codesquad.kr/jk/storeapp/data/2416b58044d49f0d3a24256f8e76163b.jpg",
            "alt": "[마더앤찬] 명란감자국  630ml",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[마더앤찬] 명란감자국 630ml",
            "description": "간간한 저염명란과 고소한 감자가 조화로운 국이에요",
            "n_price": "7,000",
            "s_price": "6,300원",
            "badge": [
                "론칭특가"
            ]
        }
    ]
}
```

</details>

<details markdown="1">
<summary>1건 조회</summary>

### 1건 조회 

- 리퀘스트 

```
GET : http://15.164.33.98/api/sidedish/soup/{id}

ex) http://15.164.33.98/api/sidedish/soup/9
```

- 리스폰스 

```
{
    "detail_hash": "9",
    "image": "http://public.codesquad.kr/jk/storeapp/data/d1fccf125f0a78113d0e06cb888f2e74.jpg",
    "alt": "[수하동] 특곰탕 850g",
    "delivery_type": [
        "새벽배송",
        "전국택배"
    ],
    "title": "[수하동] 특곰탕 850g",
    "description": "100% 한우양지로 끓여낸 70년전통의 서울식곰탕",
    "n_price": "15,000",
    "s_price": "14,200원",
    "badge": [
        "이벤트특가"
    ]
}
```

</details>

## 사이드

<details markdown="1">
<summary>전체 조회</summary>

### 전체 조회 

- 리퀘스트 

```
GET : http://15.164.33.98/api/sidedish/side
```

- 리스폰스 

```
{
    "statusCode": "Ok",
    "body": [
        {
            "detail_hash": "17",
            "image": "http://public.codesquad.kr/jk/storeapp/data/fdb0d5fcfb86e332505785225a6d9ade.jpg",
            "alt": "[마샐미디쉬] 유자소스 연근무침 250g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[마샐미디쉬] 유자소스 연근무침 250g",
            "description": "향긋한 유자향과 아삭한 연근",
            "n_price": null,
            "s_price": "6,500원",
            "badge": []
        },
        {
            "detail_hash": "18",
            "image": "http://public.codesquad.kr/jk/storeapp/data/e5646e5fc09a01a9243979b229e0572b.jpg",
            "alt": "[동네부엌] 쇠고기야채장조림 200g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[동네부엌] 쇠고기야채장조림 200g",
            "description": "부드러운 고기부터 밥비벼먹기 딱좋은 국물까지",
            "n_price": null,
            "s_price": "7,400원",
            "badge": []
        },

        중략 ... 

        {
            "detail_hash": "24",
            "image": "http://public.codesquad.kr/jk/storeapp/data/043cf496f07899e7515f761e29d1ffa9.jpg",
            "alt": "[너의반찬] 미소된장 고추무침 200g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[너의반찬] 미소된장 고추무침 200g",
            "description": "고소한 양념 때문에 손이 자꾸 가요",
            "n_price": null,
            "s_price": "4,500원",
            "badge": []
        }
    ]
}
```

</details>

<details markdown="1">
<summary>1건 조회</summary>

### 1건 조회 

- 리퀘스트 

```
GET : http://15.164.33.98/api/sidedish/side/{id}

ex) http://15.164.33.98/api/sidedish/side/17
```

- 리스폰스 

```
{
    "detail_hash": "17",
    "image": "http://public.codesquad.kr/jk/storeapp/data/fdb0d5fcfb86e332505785225a6d9ade.jpg",
    "alt": "[마샐미디쉬] 유자소스 연근무침 250g",
    "delivery_type": [
        "새벽배송",
        "전국택배"
    ],
    "title": "[마샐미디쉬] 유자소스 연근무침 250g",
    "description": "향긋한 유자향과 아삭한 연근",
    "n_price": null,
    "s_price": "6,500원",
    "badge": []
}
```

</details>

## 디테일 조회 

<details markdown="1">
<summary>1건 조회</summary>

### 1건 조회 

- 리퀘스트 

```
GET : https://h3rb9c0ugl.execute-api.ap-northeast-2.amazonaws.com/develop/baminchan/detail/{hash_code}

ex) https://h3rb9c0ugl.execute-api.ap-northeast-2.amazonaws.com/develop/baminchan/detail/H72C3
```

- 리스폰스 

```
{
    "hash": "H72C3",
    "data": {
        "top_image": "http://public.codesquad.kr/jk/storeapp/data/d1fccf125f0a78113d0e06cb888f2e74.jpg",
        "thumb_images": [
            "http://public.codesquad.kr/jk/storeapp/data/d1fccf125f0a78113d0e06cb888f2e74.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/92f556b605c4a84813070d7214c4f336.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/538b8ab021c7814aa4af860d94f81287.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/adaef08ab0680b087096afa0f0070fad.jpg"
        ],
        "product_description": "100% 한우양지로 끓여낸 70년전통의 서울식곰탕",
        "point": "142원",
        "delivery_info": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
        "delivery_fee": "2,500원 (40,000원 이상 구매 시 무료)",
        "prices": [
            "15,000원",
            "14,200원"
        ],
        "detail_section": [
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/341b8605fa224ec1808c4f169097d170.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/0228d4cb660a3cca06952917bd024dcb.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/e027227f61a93b6473e8c4bbd5c3de74.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/03ac0b09199421bb61727c667c2361f6.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/cbe4a3e12b7bdba5cf410e0e19dcf1ca.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/b58fa5791b67db106524b48442cb1c6a.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/82cfe0332f0e1c927a23b79f1d152430.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/390ca9ad5a574cbe7f3f6e26871f6690.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/e113889a6120357c8e6196802a9f155b.jpg",
            "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/967e8e1ef357e9722b796e2bcb09ba3d.jpg"
        ]
    }
}
```

</details>