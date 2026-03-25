**인공물**(Artifact)은 플레이어가 생산, 설치, 조작할 수 있는 오브젝트를 뜻한다.

<img width="777" height="355" alt="image" src="https://github.com/user-attachments/assets/312e3745-e75b-4282-82e4-8b62a7ca865d" />


| [인공위성](https://github.com/TeamCOZI/Spacial-Delivery/wiki/%F0%9F%92%A1-%EC%9D%B8%EA%B3%B5%EB%AC%BC_%EC%9D%B8%EA%B3%B5%EC%9C%84%EC%84%B1(Artificial-Satellite)) | 설비 |
| :-------------: | :-------------: |
| [모듈](https://github.com/TeamCOZI/Spacial-Delivery/wiki/%F0%9F%92%A1-%EC%9D%B8%EA%B3%B5%EB%AC%BC_%EC%9D%B8%EA%B3%B5%EC%9C%84%EC%84%B1_%EB%AA%A8%EB%93%88(Module)) | 개척 설비  |
| [코어](https://github.com/TeamCOZI/Spacial-Delivery/wiki/%F0%9F%92%A1-%EC%9D%B8%EA%B3%B5%EB%AC%BC_%EC%9D%B8%EA%B3%B5%EC%9C%84%EC%84%B1_%EC%BD%94%EC%96%B4(Core)) | 우주설비  |
| [코어 정거장](https://github.com/TeamCOZI/Spacial-Delivery/wiki/%F0%9F%92%A1-%EC%9D%B8%EA%B3%B5%EB%AC%BC_%EC%9D%B8%EA%B3%B5%EC%9C%84%EC%84%B1_%EC%BD%94%EC%96%B4-%EC%A0%95%EA%B1%B0%EC%9E%A5(Core-Station)) |  |
| [코어 엘리베이터](https://github.com/TeamCOZI/Spacial-Delivery/wiki/%F0%9F%92%A1-%EC%9D%B8%EA%B3%B5%EB%AC%BC_%EC%9D%B8%EA%B3%B5%EC%9C%84%EC%84%B1_%EC%BD%94%EC%96%B4-%EC%97%98%EB%A6%AC%EB%B2%A0%EC%9D%B4%ED%84%B0(Core-Elevator)) |  |

- 인공물(Artifact) : 플레이어가 생산, 설치, 조작할 수 있는 오브젝트
- 인공위성(Artificial Satellite) : 천체 주위를 공전하며 자원 가공, 우주선 발사, 노선 관리 등의 역할을 수행하는 공장
  - 모듈(Module) : 자원 가공, 전력 생산 등의 실질적인 기능을 담당하는 인공위성 부품
    - 공업모듈(Industrial Module) : 자원을 필요한 형태로 가공하는 모듈
    - 전력모듈(Power Module) : 전력을 생산하는 모듈
    - 물류모듈(Logistics Module) : 아이템을 이동시키는 모듈
    - 코어모듈(Core Module) : 코어 내부에만 설치할 수 있는 모듈
  - 코어(Core) : 인공위성의 중심점을 잡아주는 인공위성의 핵심 부품
  - 코어 정저장(Core Station) : 로켓, 우주선 등을 발사/착륙시킬 수 있는 인공위성 부품
  - 코어 엘리베이터(Core Elevator) : 천체로부터 자원을 수용하고 설비를 내려보낼 수 있는 인공위성 부품
- 설비(Unit) : 공업 모듈에서 생산한 아이템
  - 개척설비(Pioneer Unit) : 행성을 관리하는데 사용되는 설비
    - 채굴설비(Mining Unit) : 자원을 채굴하는데 사용되는 설비
  - 우주설비(Space Unit) : 천체 간 이동을 담당하는 설비
    - 로켓(Rocket) : 일회용으로 사용되는 우주 설비
    - 우주선(Spacecraft) : 재사용할 수 있는 우주 설비

<br><br>

## 인공물 변수
- Scale : 타일맵 상의 크기(Default : 1*1)
- Mass : 인공물의 무게(Default : 100)
- Durability : 인공물의 내구도(Default : 100)

<br><br>

## 인공물 기능
### 중력 작용
- Core와 Core에 연결된 모듈을 제외한 인공물은 중력의 영향을 받음
- 중력 영향은 Mass에 비례하여 더 강하게 영향을 받음

<br>

### 내구도와 파괴
- 인공물이 다른 오브젝트(인공물, 운석 등)에 접촉하였을 때 Durability가 감소함
- 인공물이 천체에 직접 충돌할 경우, 남은 Durability와 무관하게 0으로 소진됨
- Durability가 0으로 소진되면 해당 인공물은 파괴됨
- 수리 기능이 추가될 예정이므로 확장성을 염두해둘 것
