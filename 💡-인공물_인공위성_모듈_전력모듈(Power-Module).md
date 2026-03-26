생산, 저장 등의 전력 관리를 담당하는 모듈.

<img width="480" height="335" alt="image" src="https://github.com/user-attachments/assets/89469e1f-23ef-47d9-910f-dc737f05eda5" />

개별 전력모듈에 대한 열람은 하단 문서를 참고
| 발전모듈 | 관리모듈 |
| :---: | :---: |
| 니테인 발전기 | 배터리 |
| 항성 전지판 | 전압 조절기 |
| 항성 터빈 |  |

<br><br>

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

<br>

### 모듈

<details>
<summary>모듈 변수</summary>
<div markdown="1">

- PowerConsumption : 초당 소모하는 전력량(Default : 10)
- PowerGeneration : 초당 생산하는 전력량(Default : 100)
- PowerCapacity : 전력을 저장할 수 있는 최대량(Default : 1000)
- CraftRecipe : 해당 모듈을 제작하는데 필요한 재료 아이템의 종류와 갯수(Default : Territe 5)

</div>
</details>

<details>
<summary>모듈 기능</summary>
<div markdown="1">

- 모듈 설치
  - 코어 주위에는 공업 모듈과 전력 모듈, 물류 모듈을 설치할 수 있음
  - 설치할 수 있는 범위는 코어의 OuterTileScale의 값을 따라감
  - 코어 내부에는 코어 모듈을 설치할 수 있음
  - 설치할 수 있는 범위는 코어의 InnerTileScale의 값을 따라감
- 모듈 삭제
  - 설치한 모듈은 삭제할 수 있음
  - 모듈 삭제 시 모듈의 CraftRecipe와 InputCapacity, OutputCapacity, Capacity 내의 아이템을 코어 물류 허브로 이동함
- 모듈 이동
  - 설치한 모듈은 이동할 수 있음
  - 모듈이 이동될 위치는 고스트로 표현되며 이동하기 전까지 원위치의 모듈은 정상작동함
- 모듈 복제
  - 설치한 모듈은 복제할 수 있음
  - 모듈이 복제될 위치는 고스트로 표현됨
  - 복제할 모듈의 CraftRecipe가 부족한 경우 고스트 상태로 설치되며 재료를 투입하기 전까지 작동하지 않음
  - 모듈 복제는 InputCapacity, OutputCapacity, Capacity 내의 아이템을 복제하지 않음

</div>
</details>

<br><br>

## 전력 모듈 변수
- PowerGenConsumption : 전력 생산을 위해 투입되는 재료(Default : Liquid Nitain 1)
- GenerationTime : 재료를 소모하여 전력을 생산하는 시간(Default : 10sec)

## 전력 모듈 기능

### 모듈 연결
  - 전력모듈은 서로 다른 모듈을 연결할 수 있는 DockingPort가 존재함
  - 전력모듈의 DockingPort는 InputPort와 OutputPort, NeutralPort로 나뉨
  - InputPort는 OutputPort와, OutputPort는 InputPort와 연결 가능함
  - NeutralPort는 모든 종류의 DockingPort와 연결할 수 있음