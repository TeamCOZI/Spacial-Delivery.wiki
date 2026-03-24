코어 엘리베이터는 천체로부터 자원을 수령하거나 각종 지원 설비를 내려보낼 수 있는 인공위성 부품임

<img width="480" height="570" alt="image" src="https://github.com/user-attachments/assets/77f1304e-75ad-4f12-82fd-77335da30b63" />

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


## 코어 엘리베이터 기능
### 자원 수령
- 천체에서 채굴한 자원은 해당 천체의 인공위성의 코어 물류 허브로 저장됨
- 매 초마다 천체 채굴량에 비례하여 해당 자원을 자동으로 수령함
- 채굴되는 자원양은 천체 내 가동 중인 채굴설비에 비례하여 결정됨

<br>

### 궤도 강하
- 개척설비를 비롯한 생산품들은 궤도 강하를 통해 코어 엘리베이터에서 천체로 내려보낼 수 있음
- 궤도 강하는 다음과 같은 프로세스로 진행됨
  - 코어 물류 허브에서 생산품을 DropPodCapacity에 집어 넣음
  - 강하 버튼을 통해 생산품들을 천체로 강하시킴