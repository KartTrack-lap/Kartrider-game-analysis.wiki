# 데이터 수집 방법

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/290e8d06-7500-4447-b89f-23f0991f8ae2/Untitled.png)

- **(1) 넥슨 개발자 센터에서 제공하는 OPEN API를 이용하여 특정 기간 동안 생성 된 매치 고유 식별자(match_id) 수집**
    - `timedelta hours=1`, `limit 200`, `offset 200`을 지정하여 시간 당 400건의 매치 고유 식별자(match_id)  추출
        - timedelta hours : 파이썬의 시간 연산 객체로, ‘시간’ 단위를 의미
        - limit : 넥슨 개발자센터 api 호출 객체로 ‘조회 수’를 의미
        - offset :  넥슨 개발자센터 api 호출 객체로 ‘조회 오프셋’을 의미
- **(2) (1)에서 수집된 매치 고유 식별자(match_id)를 바탕으로 각 매치 별 상세 정보 조회**
    - 개인전 / 팀전 나누어 각 매치의 세부 정보 추출
- **(3) (2)에서 수집된 개인전, 팀전에 참여한 유저 고유 식별자 리스트로 개별 추출**
- **(4) 넥슨 개발자 센터에서 제공하는 Meta Data (JSON)를 이용하여 필요 데이터 수집**
    - 트랙 세부정보
        - 트랙 이름
        - 트랙 고유 식별자
    - 매치타입 세부 정보
        - 매치타입 명
        - 매치타입 고유 식별자

# 데이터 설명

- (1) api에서 수집한 ‘api-rawdata-singleplay’ 161,186건에서 매치 타입 명이 스피드 개인전인 매치  98,194건 추출 (넥슨 제공 meta 데이터 중 매치타입 세부 정보 데이터 활용)
- (2) 98,194건 매치 중 모든 플레이어의 rank가 0 혹은 99인 매치는 완주하지 않은 매치로 간주하고 16,239건 제외 한 81,955건 매치를 대상으로 `트랙 사용 수`, `평균 주행 시간`, `리타이어률` 지표 추출

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/16d4443b-cc7b-430a-916b-b8c20e4f6cbd/Untitled.png)

# 지표 정의

### 1. 트랙 사용 수(cnt_match)

매치(경기)에서 유저가 트랙을 선택한 횟수

### 2. 평균 주행 시간(AVG_match_time)

match_time 합계 (트랙이 플레이 된 시간) / (match_time이 있는 유저수(트랙을 플레이 한 유저 수)

### 3. 리타이어률 (percent_retire)

매치 별 리타이어한 유저 수 / 매치별 플레이한 유저 수 *100