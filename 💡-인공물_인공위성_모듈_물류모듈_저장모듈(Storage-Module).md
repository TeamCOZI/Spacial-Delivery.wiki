## 저장모듈
아이템을 저장하고 코어 물류 허브로 옮기는 기능을 지닌 물류모듈

### 저장모듈 변수
- Capacity : 아이템을 저장하는 인벤토리 칸의 갯수(Default : 9)

<br><br>

## 저장고(Warehouse)
아이템을 저장하는 저장모듈

<img width="382" height="382" alt="image" src="https://github.com/user-attachments/assets/a5124b73-d412-4a45-be87-00b744afaee4" />

<br>

### UI
<img width="729" height="405" alt="image" src="https://github.com/user-attachments/assets/64166c64-bb9a-4510-aa6f-cc0f255c8329" />

<br>

### 저장고 변수

**인공물 변수**
- Scale : 3*3
- Mass : 900
- Durability : 900

**모듈 변수**
- Color : 212, 155, 89, 255
- PowerConsumption : 10
- PowerGeneration : 0
- PowerCapacity : 0
- CraftRecipe : 탱크 4개

**저장모듈 변수**
- Capacity : 9

**저장고 변수**
- TransitCoreTime : 10sec

### 저장고 기능
- 아이템 저장
  - 저장 버튼을 누를 경우 아이템을 Capacity에 저장함
- 아이템 코어 운송
  - 운송 버튼을 누를 경우 TransitCoreTime마다 아이템을 코어 물류 허브로 운송함
