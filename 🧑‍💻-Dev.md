# 기능 명세

</br></br>

## 천체

</br>

### 대형 천체

### Star

항성의 필요 수치들을 저장하는 Component.

- Star Type : 항성의 종류. Main Sequential Star (주계열성), Red Giant (적색거성)가 있다. Star Generation Data 가 항성 분류에 의해 달라진다.

- Heat : 항성의 Heat 값.

- Solar Wind : 항성의 Solar Wind 값.

Star Type, Heat, Solar Wind 값을 Inspector 에서 수정하는 것은 의도된 것이 아니다. (Solar System Settings 에 의해 Random 하게 결정된다.)

### 중형 천체

### Planet

행성의 필요 수치들을 저장하는 Component.

- Planet Type : 행성의 종류. Terrestrial (지구형), Jovian (목성형)이 있다. Planet Generation Data 가 행성 분류에 의해 달라진다.

- Position : 항성 Gravity Radius 에 대한 Orbit 의 백분율.

- Magnetic Field : 행성의 Magnetic Field 값.

- Solar Wind : 행성의 Solar Wind 값.

- ATM : 행성의 ATM 값.

- Heat : 행성의 Heat 값.

- Scale : 행성의 Lossy Scale (부모의 Scale 에 무관한 World Level 의 Scale 값.)

Planet Type, Position, Magnetic Field, Solar Wind, ATM, Heat, Scale 값을 Inspector 에서 수정하는 것은 의도된 것이 아니다. (Solar System Settings 에 의해 Random 하게 결정된다.)

### 소형 천체

### Satellite

위성의 필요 수치들을 저장하는 Component.

- Magnetic Field : 위성의 Magnetic Field 값.

- Solar Wind : 위성의 Solar Wind 값.

- ATM : 위성의 ATM 값.

- Heat : 위성의 Heat 값.

- Scale : 위성의 Lossy Scale (부모의 Scale 에 무관한 World Level 의 Scale 값.)

Magnetic Field, Solar Wind, ATM, Heat, Scale 을 Inspector 에서 수정하는 것은 의도된 것이 아니다. (Solar System Settings 에 의해 Random 하게 결정된다.)

### 특수 천체

### Asteroid Belt

소행성대의 필요 수치들을 저장하는 Component.

</br>

## 천체 기능

### 중력

### Gravity

중력 기능을 물리적으로 적용하는 Component.

- Gravity Radius : 중력장의 범위 값.

Gravity Radius 를 Inspector 에서 수정하는 것은 의도된 것이 아니다. (Solar System Settings 에 의해 Random 하게 결정된다.)

### Gravity Field

중력장을 시각적으로 표현하는 Component.

- Line Color : 중력장의 선 색.

- Static Line Width : 중력장의 선 두께.

### 공전

### Orbit Revolution

공전 기능을 물리적으로 적용하는 Component.

- Center : 공전 모체.

- Semi Major/Minor Axis : 공전 장/단축 길이.

- Orbit Tilt Degrees : 공전 궤도 경사각.

- Revolution Period : 공전 주기.

- Current Angle : 현재 공전각.

- Is Clockwise : 활성화 시 시계 방향, 비활성화 시 반시계 방향으로 공전.

Center, Semi Major/Minor Axis, Orbit Tilt Degrees, Revolution Period, Current Angle, Is Clockwise 를 Inspector 에서 수정하는 것은 의도된 것이 아니다. (Solar
System Settings 에서 Random 하게 결정된다.)

### Orbit Visualizer

공전 궤도를 시각적으로 표현하는 Component.

- Line Color : 공전 궤도 선 색.

- Static Line Width : 공전 궤도 선 두께.

### 자원

### Resource

자원을 생성하는 Component. (이 Component 가 있어야 자원이 표시된다.)

### 편의 기능

### Icon

객체를 보기 편한 Icon 으로 표시하는 Component. (이 Component 가 있어야 Focus 가 가능하다.)

- Icon Material : Icon 의 표시 Shader.

- Icon Scale Multiply : 중력장 대비 Icon 의 크기.

- Icon Height : Icon 의 고정 크기.

- Hover Scale Multiply : Hover 됐을 때 Scale 배율.

</br></br>

## 인공물

### 코어

### 모듈

### 우주선

</br></br>

## 아이템

### 천연자원

### 가공자원
