## 개요 
- 메인, 국, 밑반찬 리퀘스트 및 리스폰스 형식 가이드 

## 메인
### 전체 조회 
- 리퀘스트 

```
GET : https://h3rb9c0ugl.execute-api.ap-northeast-2.amazonaws.com/develop/baminchan/main
``` 

- 리스폰스 

```
{
    "statusCode": 200,
    "body": [
        {
            "detail_hash": "HBDEF",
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
        {
            "detail_hash": "HDF73",
            "image": "http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
            "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "description": "편식하는 아이도 좋아하는 건강한 연근조림",
            "s_price": "5,500원"
        },
        
        중략...          
 
        {
            "detail_hash": "HF778",
            "image": "http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
            "alt": "[소중한식사] 골뱅이무침 195g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[소중한식사] 골뱅이무침 195g",
            "description": "매콤새콤달콤, 반찬으로도 안주로도 좋은",
            "n_price": "7,000",
            "s_price": "6,300원",
            "badge": [
                "이벤트특가"
            ]
        }
    ]
}
```

