# 보험 추천 API 명세서

## 1. API endpoint
- **Endpoint**: `/recommendation`
- **Method**: `POST`
- **설명**: 사용자의 입력을 기반으로 보험 상품을 추천합니다. OpenAI API를 활용하여 보험 관련 데이터를 처리하고 추천을 제공합니다.

## 2. Headers
| Header                  | 값                              |
|-------------------------|----------------------------------|
| `Authorization`          | `Bearer {OPENAI_API_KEY}`        |
| `Content-Type`           | `application/json`               |

## 3. Body

```json
{
"pet_type": "dog",
"age": 5,
"gender": 0,
"breed": 1,
"weight": 8,
"food_count": 1,
"neutered": 0,
"concerned": ["슬관절"]
}
```
| Field                  | type|
|-------------------------|----------------------------------|
| `pet_type`         | `string`                |
| `age`           | `int`               |
| `gender`           | `boolean`               |
| `breed`           | `string`               |
| `weight`           | `int`               |
| `food_count`           | `int`               |
| `neutered`           | `boolean`               |
| `concerned`           | `list`               |

## 4. Response
```json
{
  "company": "메리츠",
  "insurance": "무배당 펫퍼민트 반려견 보험",
  "special_terms": ["반려동물 의료비 특별약관"]
}
```
| Field                  | type|
|-------------------------|----------------------------------|
| `company`         | `string`                |
| `insurance`           | `string`               |
| `special_terms`           | `list`               |
