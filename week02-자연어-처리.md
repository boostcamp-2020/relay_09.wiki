## NLP 처리 서버 API 명세서
- URL : `http://27.96.131.55:1024`

| 리소스 이름(URI) | 메서드(method) | API 리소스 설명 |
|:--------:|:--------:|:--------:|
| `/nlp/{문자열}` | GET | {parameter}로 넘긴 문자열(채팅)의 긍정, 부정 여부 제공 |


| 항목 | 데이터 형 | 설명 |
|:--------:|:--------:|:--------:|
| `score` | float | 긍정 or 부정일 확률 (%) -> 가끔식 100이 넘어가는 에러가 발생(무시해도 됨) |
| `result` | str |  긍정 문자열인 경우 -> "positive" , 부정 문자열인 경우 -> "negative" | 
| `data` | str | 입력받은 문자열 |

사실상 `result` 만 받아서 사용하면 됩니다.
ex) `http://27.96.131.55:1024/nlp/좋네요` 
 ->  `{"data": "\uc88b\ub124\uc694", "score": 95.5646812915802, "result": "positive"}`


-- issue --
Django에서 케라스 모델 load 문제
https://github.com/boostcamp-2020/relay_09/issues/2