## 수송모듈
아이템 이동, 분배, 합류, 필터 등의 기능을 지닌 물류모듈

<br>

### 수송모듈 변수
- TransitTime : 수송모듈이 한 아이템을 이동시키는 시간(초)(Default : 1)

<br>

### 수송모듈 기능

**모듈 연결**
  - 수송모듈은 수송모듈이 아닌 다른 두 모듈 사이를 연결할 수 있음

**아이템 입력**
  - 물류 모듈은 다른 모듈과 연결 시 인벤토리에서 아이템을 가져옴
  - 아이템 입력을 받는 조건은 다음과 같음
    - 연결된 모듈의 DockingPort가 OutputPort일 것
    - 연결된 모듈의 OutputCapacity에 아이템이 존재할 것

**아이템 이동**
  - 물류 모듈은 아이템 입력을 통해 받은 아이템을 이동시킴
  - TransitTime의 시간마다 1타일을 이동시킴
  - 이동이 완료되어 물류 모듈의 끝부분에 도달하면 해당 아이템은 다른 모듈로 이동함

**아이템 출력**
  - 물류 모듈은 다른 모듈과 연결 시 해당 모듈의 인벤토리로 아이템을 넣음
  - 아이템 출력을 하는 조건은 다음과 같음
    - 연결된 모듈의 DockingPort가 InputPort일 것
    - 연결된 모듈의 Capacity에 해당 아이템을 넣을 여유공간이 존재할 것

<br><br>

## 수송관(Pipe)
아이템을 이동시키는 물류 모듈

<img width="239" height="380" alt="image" src="https://github.com/user-attachments/assets/bffac6c2-5295-4e6e-9945-a57b2febca47" />

<br>

### UI
<img width="1079" height="509" alt="image" src="https://github.com/user-attachments/assets/8c34859a-b67f-462e-9f00-fef7b1564d77" />

<br>

### 수송관 변수

**인공물 변수**
- Scale : 1*1
- Mass : 50
- Durability : 50

**모듈 변수**
- Color : 199, 178, 153, 255
- PowerConsumption : 1
- PowerGeneration : 0
- PowerCapacity : 0
- CraftRecipe : 파이프 1개

**수송모듈 변수**
- TransitTime : 1

<br><br>

## 분배관(Split Pipe)
아이템을 각기 다른 방향으로 분배하는 모듈

<img width="293" height="293" alt="image" src="https://github.com/user-attachments/assets/52d41dcf-cc02-41e8-b7b3-509610d07e81" />

<br>

### UI

<img width="1079" height="509" alt="image" src="https://github.com/user-attachments/assets/6fb0af9b-a991-4b2c-a43b-d3ce2723ae5b" />

<br>

### 분배관 변수

**인공물 변수**
- Scale : 1*1
- Mass : 50
- Durability : 50

**모듈 변수**
- Color : 199, 178, 153, 255
- PowerConsumption : 2
- PowerGeneration : 0
- PowerCapacity : 0
- CraftRecipe : 파이프 2개

**수송모듈 변수**
- TransitTime : 1

<br>

### 분배관 기능
- 아이템 분배
  - TransitTime마다 한 방향으로 아이템을 출력함
  - 출력방향은 시계방향 순

<br><br>

## 합류관(Merge Pipe)
서로 다른 두 개 이상의 파이프를 하나로 합치는 수송모듈

<img width="293" height="293" alt="image" src="https://github.com/user-attachments/assets/9a75d203-0503-4d37-94cd-576e7e58b7ec" />

<br>

### UI

<img width="1079" height="509" alt="image" src="https://github.com/user-attachments/assets/95b66110-4c09-4dcf-980f-0eacdd850925" />

<br>

### 합류관 변수

**인공물 변수**
- Scale : 1*1
- Mass : 50
- Durability : 50

**모듈 변수**
- Color : 199, 178, 153, 255
- PowerConsumption : 2
- PowerGeneration : 0
- PowerCapacity : 0
- CraftRecipe : 파이프 2개

**수송모듈 변수**
- TransitTime : 1

<br>

### 합류관 기능
- 아이템 합류
  - TransitTime마다 한 방향의 아이템을 입력받음
  - 입력방향은 시계방향 순

<br><br>

## 교차관(Cross Pipe)
서로 다른 두 파이프를 서로 간섭하지 않고 지나가게 하는 수송모듈

<img width="230" height="385" alt="image" src="https://github.com/user-attachments/assets/801e6a68-860d-44bd-8fba-7dd54e8efcd7" />

<br>

### UI

<img width="1079" height="509" alt="image" src="https://github.com/user-attachments/assets/6cfdfe2d-a582-4a72-9b2a-d77ae20bd78b" />

<br>

### 교차관 변수

**인공물 변수**
- Scale : 1*1
- Mass : 50
- Durability : 50

**모듈 변수**
- Color : 199, 178, 153, 255
- PowerConsumption : 2
- PowerGeneration : 0
- PowerCapacity : 0
- CraftRecipe : 파이프 2개

**수송모듈 변수**
- TransitTime : 1

<br>

### 교차관 기능
- 수송관 교차
  - 서로 다른 두 파이프를 진행방향으로 이동시킴

<br><br>

## 필터관(Filter Pipe)
특정 아이템만 입력 받는 수송모듈

<img width="230" height="230" alt="image" src="https://github.com/user-attachments/assets/8d8c7130-3dc7-44db-a191-9a7a1a600f3d" />

<br>

### UI

<img width="1079" height="509" alt="image" src="https://github.com/user-attachments/assets/98abbc77-52ed-4619-b0a8-6638adcb2255" />

### 필터관 변수

**필터관 변수**
- Scale : 1*1
- Mass : 50
- Durability : 50

**모듈 변수**
- Color : 199, 178, 153, 255
- PowerConsumption : 2
- PowerGeneration : 0
- PowerCapacity : 0
- CraftRecipe : 파이프 1개, 감지 기판 1개

**수송모듈 변수**
- TransitTime : 1

<br>

### 필터관 기능
- 아이템 필터링
  - 설정한 아이템만 통과시킴