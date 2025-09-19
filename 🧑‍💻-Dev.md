# 개발할 기능들

<br/><br/>

# 개발된 기능들

<br/>

## StarPrefab (항성)

### How to use

Scene 에 StarPrefab Drag & Drop

위치 : Transform → Position

크기 : Transfrom → Scale

중력 세기 : Gravity Source → Gravity

중력장 크기 : Gravity Source → Gravity Radius

중력장 한계선 색 : Gravity Source → Line Color

중력장 한계선 두께 : Gravity Source → Line Width

항성 색 : Star → Light Color

항성 밝기 : Star → Light Intensity

항성 빛 한계선 : Star → Light Radius

만약 항성이 다른 천체를 공전하게끔 하고 싶으면 Orbiter → Central Body → 대상 천체

<br/>

## PlanetPrefab (행성)

### How to use

Scene 에 Planet Prefab Drag & Drop

위치 : Transform → Position

크기 : Transfrom → Scale

중력 세기 : Gravity Source → Gravity

중력장 크기 : Gravity Source → Gravity Radius

중력장 한계선 색 : Gravity Source → Line Color

중력장 한계선 두께 : Gravity Source → Line Width

공전 중심 : Orbiter → Central Body

공전 속도 : Orbiter → Orbit Speed

궤도 크기 : Orbiter → X Radius, Y Radius 만약 둘이 다르면 타원형 궤도, 같으면 원형 궤도 X 가 더 크면 좌우로 넓은 타원, Y 가 더 크면 상하로 넓은 타원

공전 방향 : Orbiter → Clockwise

공전 시작 각도 : Orbiter → Current Angle

궤도 점 간격 : Orbit Visualizer → Dot Spacing

궤도 점 크기 : Orbit Visualizer → Dot Scale

<br/>

## CometPrefab (혜성)

### How to use

Planet 이랑 똑같음 근데 중력장만 없음

<br/>

## AsteroidPrefab (소행성)

### How to use

Comet 이랑 똑같음

<br/>

## AsteroidBeltPrefab (소행성대)

### How to use

Scene 에 Asteroid Belt Prefab Drag & Drop

위치 : Transform → Position

공전 중심 : Asteroid Belt Generator → Central Body

소행성 개수 : Asteroid Belt Generator → Number of Asteroids

공전 방향 : Asteroid Belt Generator → Clockwise

궤도 크기 : Asteroid Belt Generator → X Radius, Y Radius 만약 둘이 다르면 타원형 궤도, 같으면 원형 궤도 X 가 더 크면 좌우로 넓은 타원, Y 가 더 크면 상하로 넓은 타원

공전 속도 : Asteroid Belt Generator → Orbit Speed

<br/>

## Launcher (발사대)

### How to use

Scene 에 Launcher Prefab Drag & Drop

위치 : Transform → Position

발사 세기 : Slingshot Launcher → Launch Power Multiplier

당길 수 있는 범위 : Slingshot Launcher → Max Drag Distance

조준선 길이 : Slingshot Launcher → Trajectory Simulation Points

총 점 개수 : Slingshot Launcher → Number of Dots

점 크기 : Slingshot Launcher → Dot Scale

점 움직이는 속도 : Slingshot Launcher → Dot Animation Speed

점 간 고정 간격 : Dot Spacing Multiplier

발사 가능 위치 표시 : Slingshot Launcher → Show Launch Area

원 해상도 : Slingshot Launcher → Circle Segments

원 색 : Slingshot Launcher → Circle Color

원 두께 : Slingshot Launcher → Circle Width

<br/>

## CameraZoomController

### How to use

Hierarchy 창에서 우클릭 → UI → Slider

Slider 좌클릭하면 오른쪽에 Inspector 창 나오는데 Add Component → Scripts → Camera Zoom Controller

추가된 Component 에서 Target Camera → Main Camera, Zoom Slider → 아까 만든 Slider

Default Zoom : 시작 시 기본 Zoom 수치

Min Zoom : Zoom 최소치

Max Zoom : Zoom 최대치

Zoom 숫자는 커질수록 천체들이 축소됨