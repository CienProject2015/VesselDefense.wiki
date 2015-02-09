안녕하세요. 

이 Wiki에서는 Laser Collection을 짜보도록 하겠습니다.


Laser Collection이란

평소에는 충전율이 감소하고 있으며, Laser을 만나면 충전이 시작됩니다.


충전이 되지 않는 순간 즉, Laser을 만나지 않게 되면 지금까지 충전되어있는 만큼 Laser가 발사 됩니다.

Laser는 한 쌍으로 구성되어있는데,  이 중 Laser가 하나만 만나면 충전율은 50%을 넘지 못합니다.

반드시 2개의 Laser가 만나야 100%까지 충전이 됩니다. 

이를 구현하기 위해서 Trigger을 사용합니다.

Trigger란 말그대로 충돌이 일어나는 상황을 Check합니다.

따라서 Laser을 충돌체로 만든 다음 LaserCollection에 만나는 순간 OnTrigger을 통해 충전을 시작합니다.

2개를 만났을 때도 같은 함수가 실행되어야 합니다. 


Trigger는 Enter, Stay, Exit 3가지로 구분되어집니다.

충전율이 0%가 되거나, 다시 충전이 시작될 경우(laser를 만날 경우) 더 이상 Laser는 발사되지 않고 다시 충전이 시작됩니다.
