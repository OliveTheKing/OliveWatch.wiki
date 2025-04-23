
> ATT

* ATT는 GE에 의해서>만< 변경되어야 한다.
* ASC가 사용하는 모든 값은 ATT

1. Base Value != Max/Min Value
	* Max/Min Value는 또 다른 ATT로 파는 게 맞음
	* Clamping 관련 함수가 존재함
2. Meta ATT
	* Damage 같은 걸 바로 적용X
	* Damage ATT를 따로 파서 Buff/Debuff 같은 걸 적용하고 적용하기
	* GE와 데미지 계산식이 어떻게 데미지가 적용될 지에 대해 알 필요가 없으니 해당 책임을 다른 ATT로 분리하여 처리하자
		* How Much Damage -> What to do with Damage!
		* 물론 계산식과 ATT Set이 한 개인 것이 불변이라면 적용하지 않아도 됨(하지만 그럴리가. )
	* 그리고 ATT Set이 Damage로 뭘 할지 결정
3. UI와 ATT
	* ATT 변경될 시 Delegate가 실행됨
4. Drived ATT
	* ATT A에 종속된 ATT B를 ATT A의 값이 변경될 때마다 자동으로 변경할 수 있음

> ATT Set

* 단순 들고 있는 것 뿐 아니라 Manage까지
* ... 메모리 오버헤드가 큰...^^;; 아이
* C++에서만 정의 가능

1. 장비에 대하여(Trade Off)
	* ATT 대신 float으로 값 저장
	* ATT Set 부여
	* ASC 부여
2. ATT Getter /Setter 자동 생성 매크로를 ATT Set의 맨 위에 기재하고 각 값마다 사용하는 것을 권장(ATTRIBUTE_ACCESSORS)
3. instant GE로 ATT 초기화하는 것을 권장/2번 매크로로 초기화도 가능
4. PreATTChanged() 로 변경 전에 로직 처리 가능(Ex. Clamp)
5. PostGameplayEffectExecute()으로 EFF 후 로직 처리 가능
6. Aggregator(어떤 MOD를 반영할지?)의 EvaluateMetaData 로 규칙 정할 수 있음(Ex. 속도는 중첩 안 되고 제일 높은 버프만 받기)

> GE

* ATT와 Tag를 수정하는 아이
* Data-Only 클래스로, 로직이 들어가면 안 됨
* GA로 GE 적용하는 것이 일반적
* GE가 가진 MOD가 ATT를 수정하는 것!

1. MOD는 Tag를 세팅하는 것 뿐 아니라 적용 대상 Actor가 Tag를 가졌는지 여부에 따라 적용 여부를 필터링할 수 있음
2. Duration, Infinite GE의 경우 Stack으로 관리 가능(Stack의 맨 위만 실행)
3. GE는 새로운 GA를 ASC에 부여할 수 있다(해금? 느낌)
4. Tag로 다른 GE를 블락할 수도 있음
5. 실제 동작 방식은 GESpec을 생성해 얘를 적용하는 식(인스턴스 느낌)
6. Cost GE를 통해 GA의 실행을 판별 가능
7. CoolDown GE로 쿨타임 생성 가능
	* 하나의 CoolDown GE를 돌려 쓰는 식의 최적화 가능
	* CoolDown 시작/끝을 Listen 가능
8. 이미 Active된 GE의 Duration을 GESpec을 수정해 줄일 수 있음
9. 런타임에 GE를 생성(Not Instantiate)할 수도 있으나 부하가 크니 그러지 말 것...

>GA

* 플레이어가 할 수 있는 행동을 정의
* 총 쏘기, 점프, 문 열기
* 단, 기본적인 이동, UI 상호작용은 권장하지 않음

![image](https://github.com/user-attachments/assets/ca2c85c0-7630-4546-b578-59ed52fa4dca)
![image](https://github.com/user-attachments/assets/594da67b-8a7a-45ed-a4b6-4d4eb256dc68)

1. GA가 아닌 GT에도 Input 바인딩을 진행할 수 있다고 함
2. Task의 연속(후 종료)
3. 인풋에 바인딩하고 바로 실행도 있는데 우회 실행에 4가지 방법이나 있음(태그, 클래스, spec, 이벤트)
4. GA 종료 시 EndAbility 호출 필수
5. 패시브 스킬은 grant 직후 실행되어 종료되지 않음(OnAvatarSet() 오버라이드 하면 됨)
6. 캔슬 가능(CancelAbility())
7. Active 된 Ability 가져오는 법 -> ASC에서 활성화된 Ability 검색
8. 이미 빌트인으로 Block/Require 태그들이 존재함! 이걸로 스킬 활성화 제어 가능
9. grant 시에 GASpec이 생성
10. 실행 전 미리 CheckCost, CheckCooldown을 함
11. 레벨링 가능
12. Ability 도 Set의 개념 존재

> AT

* GA 내에서 시간에 걸쳐 실행 Or 특정 조건 만족 시 델리게이트로 실행
* 플레이어 입력 감지/처리, 애니메이션 몽타주 재생, GE 변화 감지 및 반응, ATT 변화 감지 및 반응, 등...
* 기본적으로 목적 달성 시 델리게이트 호출이 되도록 구성되어있음

> GC (Gameplay Cues)


