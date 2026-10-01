# 플레이루프: 전투 -> 결산 -> 업그레이드

# 전투

## 화면 구성

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/b27d1ac0-bb02-4973-8268-382d85ff5129" />

## 플레이어

<img width="492" height="325" alt="Pasted image 20260928104605" src="https://github.com/user-attachments/assets/f8dd7988-68f6-45c6-9cc9-aa038a785d8c" />

- 마우스 위치를 따라다니는 원형 브레이커
- 브레이커 피해량, 공격 속도, 공격 반지름
	- 기본 피해량 1부터 시작
	- 피해량 및 체력은 정수로 떨어짐
	- 공격 속도는 주기로 표현하지 말고, 공격 속도로 표현하는 게 좋아보임
- 치명타 확률 존재
	- 치명타 피해 배율 (기본 +100%, 2배)
- 클릭은 유효한 입력이 아님
	- 수동 클릭은 공격에 영향을 주지 않음
	- 플레이어 입력과 무관하게 공격 주기마다 자동 공격
- 타격 순간 시각적 효과
	- 빠르게 살짝 커졌다가 작아짐 (버튼 클릭 효과)
	- 실제 타격 판정 영역을 바꾸면 안됨
	- 치명타 발동 시 노란색으로 빛남<br><img width="147" height="121" alt="Pasted image 20260928110941" src="https://github.com/user-attachments/assets/9245d1ac-a1a4-44c2-938f-a51502578b6b" /><img width="147" height="127" alt="Pasted image 20260928111005" src="https://github.com/user-attachments/assets/8fa4ae4b-57d3-40e5-8841-cea3155a228c" />


## 행성류

| 소행성                                  | 행성                                   | 별                                    |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| <img width="150" height="116" alt="Pasted image 20260928104702" src="https://github.com/user-attachments/assets/70e08fe9-bacb-4718-af46-21277e8a059a" /> | <img width="185" height="103" alt="Pasted image 20260928105059" src="https://github.com/user-attachments/assets/9865c4ef-7dbc-45d1-b5cb-db150682db07" /> | <img width="117" height="102" alt="Pasted image 20260928105149" src="https://github.com/user-attachments/assets/f9765b43-5c6c-4b24-b281-3e6da0ab3df6" /> |
- 블랙홀을 중심으로 한 띠 영역 내 랜덤 위치 생성<br><img width="302" height="298" alt="Pasted image 20260928110022" src="https://github.com/user-attachments/assets/3a942c8b-539a-4985-a617-4171fa9431b7" />
- 브레이커 공격 대상
	- 정수 체력
- 충돌체 판정이 아님 (겹침 허용)
	- 트리거
	- 원형 히트박스
	- 단, 너무 가까워지면 약간의 척력 효과는 발생하는 듯함
		- 생성 시 위치가 겹쳐지는 것 방지 목적인듯
- 랜덤 각속도로 자전
- 블랙홀을 중심으로 공전
	- 공전 속도는 블랙홀과의 거리에만 의존
		- 중심에 가까울 수록 빠름
		- 크기와는 무관
- 파괴되면 돈을 주고, 파편이 블랙홀 중심으로 빨려들어감
	- 체력이 높을 수록 더 많은 돈 획득
- '질량' 개념
	- 질량 증가 업그레이드 항목이 있음
	- 행성의 체력이 증가하지만, 그 이상으로 돈 획득량이 증가
		- 체력 대비 골드 획득량은 질량이 높을 수록 크게 증가해야 함
		- 자잘한 행성 파괴보다 새롭게 등장한 단단한 행성 파괴가 확실한 이득
	- 행성은 질량이 증가할 수록 색상이 변함
		- 빨->주->노->초->파->보

## 행성별 특수효과

| 단계  | 효과 종류  | 내용                                       |
| --- | ------ | ---------------------------------------- |
| 소행성 | 전기 소행성 | 파괴 시 주변 행성에 연쇄 피해                        |
| 소행성 | 황금 소행성 | 파괴 시 돈 획득량 증가                            |
| 행성  | 달      | 파괴 시 짧은 시간 동안 공격 속도, 공격 범위 버프 제공 (중첩 가능) |
| 행성  | 혜성     | 파괴 시 짧은 시간 동안 치명타 버프 제공 (중첩 가능)          |
| 별   | 전기 별   | 파괴 시 주변 행성에 연쇄 피해                        |
| 별   | 레이저 별  | 파괴 시 직선 범위 피해를 주는 레이저 생성                 |
| 별   | 슈퍼노바 별 | 파괴 시 넓은 원형 범위 피해를 주는 폭발 발생               |
- 등장 확률은 첫 해금과 동시에 고정
	- 예: 전기 소행성 해금 시, 소행성 생성마다 일정 확률로 전기 소행성이 됨
### 1. 소행성

#### 전기 소행성

<img width="461" height="424" alt="Pasted image 20260928112744" src="https://github.com/user-attachments/assets/f6bf7176-b6ce-47f2-b454-7f82e5ce5ea2" />

- 파괴 시 주변 행성에 연쇄 피해
	- 브레이커와 별도의 피해량
	- 최대 연쇄 횟수
	- 갈라질 확률: 파괴 지점으로부터 번개가 여러 갈래로 나갈 수 있게 됨
		- 각각의 줄기가 최대 연쇄 횟수만큼 연쇄
	- 타격 대상은 중복되지 않음
	- 연쇄 범위는 명시되어 있지 않지만, 내부적으로 필요할듯
- 자체적인 치명타 확률을 가짐
	- 전기 치명타도 노란색 효과<br><img width="397" height="342" alt="Pasted image 20260928113302" src="https://github.com/user-attachments/assets/ea483425-fce3-4e89-8b64-626d610d325c" />


#### 황금 소행성

<img width="131" height="98" alt="Pasted image 20260928114201" src="https://github.com/user-attachments/assets/c5b4fdf3-f010-46f4-aff1-5368d6b6425a" />

- 파괴 시 돈 획득량 증가
- 기본은 1.5배, 이후 업그레이드로 배율 증가
- 자체적인 치명타 확률을 가짐
	- 치명타 발생 시 획득량 배율이 2배로 적용
### 2. 행성

#### 달

| 달을 가진 행성                             | 버프 획득 시 (3중첩)                        |
| ------------------------------------ | ------------------------------------ |
| <img width="110" height="98" alt="Pasted image 20260928114700" src="https://github.com/user-attachments/assets/398198de-021b-4405-94a8-f824530be84d" /> | <img width="176" height="153" alt="Pasted image 20260928114754" src="https://github.com/user-attachments/assets/616cc6c6-9c36-4b70-8a2c-7a5478806b94" /> |
- 행성 생성 시 일정 확률로 행성 주변을 공전하는 달이 함께 생성 (독립적인 오브젝트가 아닌 해당 행성에 귀속된 시각 효과)
- 달을 가진 행성을 파괴 시, 일정 시간 버프 획득
	- 브레이커 반경 증가
	- 브레이커 공격속도 증가
	- 버프 지속 시간
- 버프는 중첩 가능
	- 합연산
	- 각 버프는 독립적인 지속시간을 가짐
	- 달 1개를 획득한 상태에서 다른 달 행성을 파괴해 추가 버프를 얻어도, 기존 달의 지속시간이 갱신되지 않음

#### 혜성

| 혜성 모습                                | 버프 획득 시 (달 4중첩, 혜성 1중첩)              |
| ------------------------------------ | ------------------------------------ |
| <img width="148" height="123" alt="Pasted image 20260928115514" src="https://github.com/user-attachments/assets/2081c6c2-743f-44b9-a8f5-979231ec7ce3" /> | <img width="168" height="155" alt="Pasted image 20260928115542" src="https://github.com/user-attachments/assets/5673e5e0-ac3b-4545-9127-c48bfddb2bcf" /> |
- 일정 확률로 빠르게 공전하는 혜성 등장<br><img width="820" height="677" alt="Pasted image 20260928115805" src="https://github.com/user-attachments/assets/f2ed92dc-0f95-4376-9704-163db6dc1f48" />

	- 일정 주기마다, 일정 확률로 생성
- 체력은 1 (한 방에 파괴됨)
- 돈은 주지 않음
- 파괴 시 일정 시간 버프 획득
	- 획득 동안 달과 유사하게 무지개 원 공전 효과가 발생
	- 브레이커 자체에도 무지개 효과가 씌워짐
- 획득 시간 동안, 모든 공격이 치명타로 적용
	- 보너스 피해량 배율 적용 (중첩 가능)
		- 이건 브레이커로 직접 타격하는 것에만 적용
		- 전기 소행성 등의 치명타 확률은 그대로
	- 예를 들어, 치명타 피해량이 2배(+100%)인데, 혜성 버프 2중첩 획득, 혜성당 보너스 배율이 50%라면, (100 + 50 x 2 = 200%)의 추가 피해, 즉 3배의 피해를 입힘
	- 버프 지속 시간
### 3. 별

#### 전기 별

<img width="122" height="128" alt="Pasted image 20260928120429" src="https://github.com/user-attachments/assets/126392e9-5941-4a12-9bd7-7d66497c3a73" />

- 효과는 전기 소행성과 같음
- 단, 전기 별과 전기 소행성은 각각의 스펙을 가짐
	- 피해량
	- 연쇄 횟수
	- 갈라질 확률
- 전기 별의 번개 색깔은 해당 별의 색깔을 따라감
- 치명타는 없음

#### 레이저 별

| 외형                                   | 파괴 시                                 |
| ------------------------------------ | ------------------------------------ |
| <img width="149" height="150" alt="Pasted image 20260928121720" src="https://github.com/user-attachments/assets/7c78b6a6-b940-40d8-a53b-c60d07703394" /> | <img width="743" height="275" alt="Pasted image 20260928121906" src="https://github.com/user-attachments/assets/89e11274-933d-4508-82b6-48a73dad86f0" /> |

- 파괴 위치를 중심으로 렌덤한 방향 직선 레이저 발생
- 레이저 경로 상의 모든 행성에 피해
	- 너비(범위)
	- 피해량
	- 치명타 확률
	- 치명타 보너스 (피해 배율)
- 레이저 색깔은 해당 별의 색깔을 따라감

#### 슈퍼노바 별

| 외형                                   | 파괴 시                                 |
| ------------------------------------ | ------------------------------------ |
| <img width="107" height="123" alt="Pasted image 20260928122625" src="https://github.com/user-attachments/assets/56781188-33d3-4981-9193-fbbc6be053ca" /> | <img width="743" height="600" alt="Pasted image 20260928122700" src="https://github.com/user-attachments/assets/3257f983-9743-43ed-9b2b-ee9b9010edf4" /> |

- 파괴 시 폭발, 넓은 원형 범위에 피해를 입힘
	- 백분율 피해
	- 반경
- 피해량은 고정 수치가 아닌, 대상 체력 비례로 적용
	- 기본값은 체력의 20%
- 다른 특수 행성(전기, 레이저, 슈퍼노바, 혜성 등)을 타격하지 않음
	- 슈퍼노바는 파괴 효과 연쇄 발동을 유발하지 않음

## 제한 시간

<img width="153" height="83" alt="Pasted image 20260928124550" src="https://github.com/user-attachments/assets/217f61f0-bf71-4049-a88b-66ccd55642b6" />

- 화면 좌상단에 표시 (초단위, 소수 한 자리까지)
- 추가 시간을 얻을 수 있음
	- 행성 파괴 시 (일정 확률)
	- 블랙홀 성장 시 (고정 수치)

## 블랙홀

<img width="263" height="207" alt="Pasted image 20260928105608" src="https://github.com/user-attachments/assets/f9e6dafe-a2af-43a5-88b2-81d0ea891abb" />

- 원점`(0, 0)`에 고정된 오브젝트
- 파편을 빨아들일 때마다 경험치 상승
	- 상승치는 파괴한 행성의 체력에 비례
	- 블랙홀 주변의 원형 게이지로 표시됨
- 게이지가 가득 차면 성장
	- 성장 시 블랙홀을 중심으로 퍼져나가는 파동 효과 발생<br><img width="582" height="510" alt="Pasted image 20260928111541" src="https://github.com/user-attachments/assets/879d7118-dc30-4e3d-85a0-733d1b14f66b" />

- 레벨업 할 수록 다음 성장까지의 요구치 증가

## 도달한 이정표

<img width="960" height="540" alt="Pasted image 20260928125940" src="https://github.com/user-attachments/assets/24d8e12c-780f-416b-a566-ad7d0a0bd0e1" />

- 일종의 스테이지 개념
- 블랙홀이 일정 레벨(10, 20, ...)에 도달할 때마다 보너스 금액 지급
- 이후 업그레이드는 노드 색이 달라지고, 핵심 변화가 발생
	- 소행성 -> 행성 등<br>
<img width="835" height="478" alt="Pasted image 20260928130120" src="https://github.com/user-attachments/assets/e575b87e-80b8-4b15-bf8f-7697b4866cbc" />

- 블랙홀 시작 레벨이 변경
- 이정표가 진행될 수록, 카메라가 더 축소되어 넓은 영역을 비춤

|초반|후반|
|----|----|
|<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/e3f54596-e800-4313-a8ab-7c767ca6d086" />|<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/9d87f715-7f34-48aa-9fc8-45c8d61dffd8" />|


# 결산

<img width="1068" height="764" alt="Pasted image 20260928124207" src="https://github.com/user-attachments/assets/14f27ab1-6985-40fa-80f3-0ae1c1b9b15b" />

- 이번 전투의 자세한 통계 제공
	- 블랙홀 레벨
	- 획득한 돈
		- 행성 종류별 + 총 획득량
	- 입힌 피해량
	- 추가 시간 획득량
	- ...
- 업그레이드하거나, 즉시 전투 재시작 가능 (돈이 모자란 경우)
# 업그레이드

<img width="960" height="540" alt="Pasted image 20260928124428" src="https://github.com/user-attachments/assets/68223555-02b0-4771-b319-55eaa5fb820c" />

- 그래프 구조
	- 인접한 노드가 해금되어야 구매 가능
	- 해금 노드/미해금 노드(구매/내용 확인 가능)/미개방 노드(구매 불가)
	- <img width="289" height="234" alt="Pasted image 20260928125604" src="https://github.com/user-attachments/assets/918ac06b-97a5-4e43-a42c-6bb8e3ad4c84" />
- 마우스 올리면 안내창 UI 생성
	- 업그레이드 이름
	- 상승 수치 (+1)
	- 전후 수치 비교 (2 to 3)
	- 가격
	- <img width="347" height="240" alt="Pasted image 20260928125751" src="https://github.com/user-attachments/assets/a3bedb0a-c8d9-4ede-9c46-695e2177fd11" />

# 기타 설정

- 라이트/다크 모드 설정 가능<br>
<img width="960" height="540" alt="Pasted image 20260928125110" src="https://github.com/user-attachments/assets/cecd1c81-a87d-4a67-a663-2a64c455dc1d" />

- 피해량 수치/돈 획득량 수치 텍스트 온오프 가능
- 파괴 파티클, 블랙홀 성장 시 파동 효과 온오프 가능