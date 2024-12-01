# 보험 추천 API 명세서

## 1. API endpoint
- **Endpoint**: `/recommend`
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
"weight": 3.5,
"food_count": 1.5,
"neutered": 0,
"current_disease": 0
}
```
| Field                  | type|
|-------------------------|----------------------------------|
| `pet_type`         | `string`                |
| `age`           | `int`               |
| `gender`           | `int`               |
| `breed`           | `int`               |
| `weight`           | `float`               |
| `food_count`           | `float`               |
| `neutered`           | `int`               |
| `current_disease`           | `int`               |

## 4. Response
```json
{
  "disease": 0
}
```
| Field                  | type|
|-------------------------|----------------------------------|
| `disease`         | `int`                |
