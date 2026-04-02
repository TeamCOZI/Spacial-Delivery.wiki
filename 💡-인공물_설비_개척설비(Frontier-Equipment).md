개척 설비는 천체에 투입되어 자원을 탐색, 채굴하는 설비임.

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

### 설비
<details>
<summary>설비 변수</summary>
<div markdown="1">

- CraftRecipe : 해당 모듈을 제작하는데 필요한 재료 아이템의 종류와 수량

</div>
</details>

<br><br>

## 개척 설비 변수


- Scale : 타일맵 상의 크기(Default : 1*1)
- Mass : 인공물의 무게(Default : 100)
- Durability : 인공물의 내구도(Default : 100)
- CraftRecipe : 해당 모듈을 제작하는데 필요한 재료 아이템의 종류와 수량