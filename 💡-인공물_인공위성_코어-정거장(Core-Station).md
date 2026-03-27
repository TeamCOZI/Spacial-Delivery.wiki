코어 정거장은 우주선, 로켓 등의 우주설비를 발사시키고 회수 수 있는 인공위성 부품임

<img width="480" height="570" alt="image" src="https://github.com/user-attachments/assets/a892f459-e9d3-44d1-ae23-bcd029890ab0" />

### UI

<img width="708" height="417" alt="image" src="https://github.com/user-attachments/assets/45af7130-2169-43e3-9d0e-b315b03f2330" />

<br>

### 코어 정거장 변수

**인공물 변수**
- Scale : 7*7
- Mass : 2450
- Durability : 2450

<br><br>

### 코어 정거장 기능
- 우주설비 발사
  - 우주설비 발사는 다음의 프로세스를 거침
    - 발사할 우주설비를 선택함
    - 우주설비에 주입할 Fuel을 선택하여 채워넣음
    - 선택적으로 ProjectileCapacity 내에 아이템을 넣어서 발사 가능
    - 준비 완료 버튼을 통해 발사할 궤도를 확인함
    - 발사를 눌러 우주설비를 발사시킴
- 우주설비 회수
  - 우주설비 회수는 다음의 조건을 충족할 시 회수할 수 있음
    - 우주설비가 해당 코어 정거장에서 발사한 발사체가 아님
    - 우주설비가 DockingZone 내로 진입함
  - 회수된 우주설비는 HangerCapacity에 저장됨

