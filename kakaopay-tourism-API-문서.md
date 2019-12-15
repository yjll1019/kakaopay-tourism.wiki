## FileUpload
### csv 데이터 파일을 데이터 베이스에 저장하는 api
> POST /files HTTP/1.1

## Program
### 생태 관광 정보 데이터를 저장하는 api
> POST /programs HTTP/1.1

### 생태 관광 정보 데이터를 조회하는 api
> GET /regions/{regionId} HTTP/1.1

### 생태 관광 정보 데이터를 수정하는 api
> PUT /programs/{programId} HTTP/1.1

### 특정 지역에서 진행되는 프로그램명과 테마를 출력하는 api
> GET /programs HTTP/1.1

### 프로그램 소개 컬럼에서 특정 문자열이 포함된 서비스 지역 개수를 출력하는 api
> GET /programs/search/introduces HTTP/1.1

### 모든 레코드에 프로그램 상세 정보를 읽어와서 입력 단어의 출현빈도수를 출력하는 api
> GET /programs/search/contents HTTP/1.1

## ProgramRecommender
###  지역명과 관광 키워드를 입력받아 추천 프로그램의 코드를 출력하는 api
> POST /programs/recommend HTTP/1.1