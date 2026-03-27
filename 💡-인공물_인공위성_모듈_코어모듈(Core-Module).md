코어 내부에만 설치할 수 있는 특수한 모듈

<img width="734" height="284" alt="image" src="https://github.com/user-attachments/assets/7baf6167-7181-4fd2-8575-441cfc1d0ffa" />

### 코어 모듈 변수
- 공통된 변수가 없음

### 코어 모듈 기능
- 코어 내부 설치
  - 코어 모듈은 코어 내부에서만 설치할 수 있음
  - 코어 모듈의 설치 공간은 코어의 InnerTileScale로 결정됨

<br>

## 코어 물류 허브(Core Logistics Hub)
아이템 별 저장량, 생산/소비 통계를 확인할 수 있는 코어모듈

<img width="324" height="324" alt="image" src="https://github.com/user-attachments/assets/eda465b4-c78f-4b14-ba24-720425a998c3" />

<br>

### UI

<img width="607" height="400" alt="image" src="https://github.com/user-attachments/assets/31509070-f33f-4a12-9181-da70910f64d2" />

<br>

### 코어 물류 허브 변수

**인공물 변수**
- Scale : 3*3
- Mass : 900
- Durability : 900

**모듈 변수**
- Color : 127, 145, 255, 255
- PowerConsumption : 0
- PowerGeneration : 0
- PowerCapacity : 0
- CraftRecipe : 기본 탑재

**코어 물류 허브 변수**
- Capacity : 50

<br>

### 코어 물류 허브 기능
- 아이템 저장
  - 특정 조건을 충족한 아이템은 코어 물류 허브의 Capacity 내로 저장됨
  - 코어 물류 허브에 저장될 수 있는 아이템 조건은 아래와 같음
    - 코어 정거장에서 전송된 아이템
    - 코어 엘리베이터에서 전송된 아이템
    - 저장고 모듈에서 전송된 아이템
    - 모듈 삭제를 통해 회수된 아이템
  - 코어 물류 허브의 Capacity는 아이템 스택 최대 수량이 9999임
    - 예시 : 테라이트 액상의 최대 중첩 가능 수량은 50개이나, 코어 물류 허브에 저장 시 9999까지 저장 가능
- 아이템 통계
  - 코어 물류 허브 내 아이템을 클릭하면 해당 아이템에 대한 생산/소비 통계를 조회할 수 있음

<br><br>

## 코어 전력소(Core Power Control)
전력을 생산하고 저장하며 인공위성 전체의 전력 통계를 확인할 수 있는 코어모듈

<img width="324" height="324" alt="image" src="https://github.com/user-attachments/assets/5e458028-baff-4c07-a1f8-747a98152cfc" />

<br>

### UI

<img width="404" height="404" alt="image" src="https://github.com/user-attachments/assets/7a7042f9-2657-4862-91fa-2d2571b0d4f6" />

<br>

### 코어 전력소 변수

**인공물 변수**
- Scale : 3*3
- Mass : 900
- Durability : 900

**모듈 변수**
- Color : 244, 255, 0, 255
- PowerConsumption : 0
- PowerGeneration : 500
- PowerCapacity : 1000
- CraftRecipe : 기본 탑재

**코어 물류 허브 변수**
- Capacity : 50

<br>

### 코어 전력소 기능
- 전력 생산
  - 코어 전력소는 제약 없이 PowerGeneration만큼의 전력을 생산할 수 있음
- 전력 저장
  - 코어 전력소는 제약 없이 PowerCapacity만큼의 전력을 저장할 수 있음
- 전력 통계
  - 코어 전력소는 전력 생산/소비에 대한 통계를 확인할 수 있음

<br><br>

## 코어 제작소(Core Fabricator)
아이템을 소모하여 설비를 제작할 수 있는 코어모듈
소형, 중형, 대형, 병합으로 나뉨

<img width="351" height="291" alt="image" src="https://github.com/user-attachments/assets/68f4e6be-8c28-4dca-9366-95ea04ed2bbb" />

<br>

### UI

<img width="632" height="407" alt="image" src="https://github.com/user-attachments/assets/ef73025f-dc72-4f7f-a1ea-5c495898b6ee" />

<br>

### 코어 제작소 변수

**인공물 변수**
- Scale : 1*1 / 1*2 / 1*3 / 1*4
- Mass : 100 / 200 / 300 / 400
- Durability : 100 / 200 / 300 / 400

**모듈 변수**
- Color : 0, 67, 170, 255
- PowerConsumption : 0
- PowerGeneration : 0
- PowerCapacity : 0
- CraftRecipe : 
<img width="1398" height="92" alt="image" src="https://github.com/user-attachments/assets/667dd3a5-6964-443d-9d77-5dd148e9ebd3" />

<br>

### 코어 제작소 기능
- 레시피 조회
  - 병합 제작소에서 만들 수 있는 레시피를 조회할 수 있음
  - 코어 물류 허브에 레시피 재료가 충분할 경우에만 제작 가능
- 제작
  - 제작할 갯수를 정하고 제작을 진행
  - 제작은 레시피마다 제작 시간이 존재하고 제작이 완료되면 결과물 산출
  - 제작을 자동화할 수 있으며 자동화 시 수동으로 정지할 때까지 제작 진행
  - 자동화된 상태에서 재료가 소진될 시 다시 보충될 때까지 일시정지함
  - 제작이 완료된 결과물은 코어 물류 허브로 저장됨

<br><br>

## 코어 연료 교반기(Core Fuel Agitator)
연료, 촉매 등을 섞어 아이템을 제작

<img width="203" height="204" alt="image" src="https://github.com/user-attachments/assets/28c39fdc-7bac-470c-a42c-eac0b8b26c65" />

<br>

### UI

<img width="705" height="416" alt="image" src="https://github.com/user-attachments/assets/f5b602ba-f00c-45b1-8a2a-c8724deadf27" />

<br>

### 코어 연료 교반기 변수

**인공물 변수**
- Scale : 2*2
- Mass : 400
- Durability : 400

**모듈 변수**
- Color : 0, 63, 35, 255
- PowerConsumption : 0
- PowerGeneration : 0
- PowerCapacity : 0
- CraftRecipe : 강화판 4, 탱크 4, 회전자 4


<br>

### 코어 연료 교반기 기능
- 연료 교반
  - 연료, 촉매, 고급촉매 계열 아이템을 섞어 합성연료를 제작함
  - 진행과정은 다음과 같음
    - 코어 물류 허브 Capacity에서 교반할 아이템들을 선택
    - 각 아이템별 수량을 결정
    - 제조할 갯수(Default : 1)를 설정하고 제조 버튼 입력
    - 제작된 아이템이 OutputCapacity내에 표기, 실제로는 코어 물류 허브로 바로 저장
  - 합성연료의 계산식
    - 연료 : 기본적인 연료. +n만큼 추진력을 더함. 넣은 갯수를 a라 가정할 시 +n*a으로 계산
    - 촉매 : 연료에 배율을 더해주는 아이템. 연료 추진력을 *n만큼 증가시킴. *n*a로 계산
    - 고급촉매 : 촉매 처리된 연료에 배율을 더해주는 아이템. 연료 추진력을 *n만큼 증가시킴. *n^a로 계산
    - 예시
      - 추진력이 1인 연료 3개, 배율이 2인 촉매 3개, 배율이 2인 촉매 3개
      - 교반식 : (1*3)*(2*3)*(2^3) = 144

<br><br>