인공위성을 구성하는 중심 부품으로, 인공위성 1개당 1개의 코어만 존재함.<br>
코어에 모듈을 도킹하고, 도킹된 모듈에 다시 다른 모듈을 도킹하는 것으로 인공위성을 확장할 수 있음.

<img width="469" height="508" alt="image" src="https://github.com/user-attachments/assets/549fc02d-d647-4c59-86e3-c5ffd8d4c949" />

검정색, 9*9 크기의 정사각형이 코어.<br>
반원 모양으로 파인 부분이 코어의 DockingPort.<br>
코어의 DockingPort는 OutputPort만 존재함.

<br>

## 코어 변수

### 기존 변수
- Scale : 9*9
- Mass : 8100
- Durability : 8100

<br>

### 코어 변수
- Altitude : 공전 모체로부터 떨어져있는 거리(Default : 15)
- OrbitSpeed : 코어가 공전하는 주기(Default : 1)
- OuterTileScale : 외부 타일맵의 크기(Default : 100*100)
- InnerTileScale : 내부 타일맵의 크기(Default : 9*9)

<br><br>

## 코어 기능

### 모듈 연결
  - 코어는 모듈을 연결할 수 있는 DockingPort가 존재함
  - 코어의 DockingPort는 OutputPort만 존재함
  - OutputPort는 InputPort와 연결 가능함

<br>

### 궤도 공전
- 코어는 중력의 영향을 받지 않고 천체처럼 고정 궤도를 공전함
- 공전 반지름은 Altitude + 공전 모체의 반지름
- 공전 속도는 OrbitSpeed를 주기로 1번 공전함(OrbitSpeed가 1이면 1주기당 1공전)

<br>