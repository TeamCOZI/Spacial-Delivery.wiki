코어 정거장은 우주선, 로켓 등의 우주설비를 발사시키고 회수 수 있는 인공위성 부품임

<img width="480" height="570" alt="image" src="https://github.com/user-attachments/assets/a892f459-e9d3-44d1-ae23-bcd029890ab0" />

## 부모 변수 및 기능
### 인공물
<details>
<summary>인공물 변수</summary>
<div markdown="1">

- Scale : 타일맵 상의 크기(Default : 1*1)
- Mass : 인공물의 무게(Default : 100)
- Durability : 인공물의 내구도(Default : 100)

</div>
</details>

<details>
<summary>인공물 기능</summary>
<div markdown="1">

- 중력 작용
  - Core와 Core에 연결된 모듈을 제외한 인공물은 중력의 영향을 받음
  - 중력 영향은 Mass에 비례하여 더 강하게 영향을 받음
- 내구도와 파괴
  - 인공물이 다른 오브젝트(인공물, 운석 등)에 접촉하였을 때 Durability가 감소함
  - 인공물이 천체에 직접 충돌할 경우, 남은 Durability와 무관하게 0으로 소진됨
  - Durability가 0으로 소진되면 해당 인공물은 파괴됨
  - 수리 기능이 추가될 예정이므로 확장성을 염두해둘 것

</div>
</details>

<br><br>

## 코어 정거장 변수
- HangerCapacity : 발사체를 저장하는 인벤토리 칸의 갯수(Default : 10)
- DockingZone : 발사체를 회수하는 영역의 크기, 코어 정거장 위에 위치함(Default : 9*10)

<br><br>

## 코어 정거장 기능
### 우주설비 발사
- 우주설비 발사는 다음의 프로세스를 거침
  - HangerCapacity에서 발사할 우주설비를 선택함
  - 우주설비에 주입할 Fuel을 선택하여 채워넣음
  - 준비 완료 버튼을 통해 발사할 궤도를 확인함
  - 발사를 눌러 우주설비를 발사시킴

<br>

### 우주설비 회수
- 우주설비 회수는 다음의 조건을 충족할 시 회수할 수 있음
  - 우주설비가 해당 코어 정거장에서 발사한 발사체가 아님
  - 우주설비가 DockingZone 내로 진입함
- 회수된 우주설비는 HangerCapacity에 저장됨

