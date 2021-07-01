**xv6 project1 milestone1**
----------------------------
project1은 기존의 xv6 스케쥴러를 stride scheduling 기법을 탑재한 MLFQ 스케쥴러로 바꾸는 것입니다. 우선 milestone1의 목표는 추상화 레벨(abstraction level)에서 스케쥴러를 디자인하는 것입니다.
*  MLFQ : Multi-Level Feedback Queue의 약자로, 효율적인 프로세스 스케쥴링을 위해 사용되는 자료구조.
*  stride scheduling : 프로세스가 일정한 CPU time을 점유하도록 보장해주는 결정론적인 비례지분 스케쥴링 기법(deterministic resource proportional-share algorithm).

**Scheduling Performance Metric and Policy**
---------------------------------------------
#### Metric
* turnaround time : 프로세스가 스케쥴러에 들어오고 나서부터 끝날 때까지 걸린 시간
* response time : 프로세스가 스케쥴러에 들어오고 나서부터 처음 실행될 때까지 걸린 시간
* fairness : 프로세스들을 공평하게 스케쥴링 하는 것

#### Policy
* Round-Robin : 프로세스들을 순차적으로 돌아가며 스케쥴링 하는 정책. response time과 fairness가 좋다.
* STCF(Shortest To Completion First) : 동작 시간이 짧은 프로세스를 우선적으로 스케쥴링 하는 정책. turnaround time이 좋다. **하지만 OS는 프로세스가 언제 종료되는지 알지 못한다.**


**MLFQ Abstraction Design**
---------------------------
MLFQ는 Round-Robin 정책을 통해 response time과 fairness를 만족시킵니다. 또한, 프로세스의 과거의 동작 시간을 바탕으로 앞으로의 예상 동작시간을 예측하는 디자인 철학을 사용함으로써 STCF 정책을 근사적으로 구현합니다. 따라서 앞서 말한 3가지 scheduling performance metric을 모두 충족하게 됩니다.

#### MLFQ 구조
3-level 연결리스트 기반 큐(구현할 때 배열 기반으로 바꾸었습니다.)

#### Data
프로세스(struct proc*)

#### Operation
1. enqueue(MLFQ, p) : MLFQ에 프로세스를 추가한다.
2. top(MLFQ) : MLFQ에서 우선순위가 가장 높은 프로세스를 반환한다.
3. dequeue(MLFQ, p) : MLFQ에서 프로세스를 삭제한다.
4. decrease(MLFQ, p) : 프로세스를 현재 속한 큐보다 한 단계 우선순위가 낮은 큐로 이동시킨다.
5. boost(MLFQ) : 우선순위가 낮은 큐에 있는 프로세스들을 가장 우선순위가 높은 큐로 이동시킨다.    
6. isEmpty(MLFQ) : MLFQ내 프로세스의 존재 여부를 반환한다.


#### Scheduling Algorithm
1. 프로세스가 생성되면 가장 우선순위가 높은 큐에 위치시킨다.
2. 우선순위가 높은 큐부터 그 안에 프로세스가 존재하는지 탐색한다.
3. 동일한 레벨의 큐에 있는 프로세스 간에는 Round Robin 방식으로 스케쥴링한다.(response time, fairness)
4. 현재 위치한 큐에서 해당 큐의 time allotment보다 더 많은 CPU 시간을 사용했다면 프로세스를 한 단계 낮은 우선순위의 큐로 이동시킨다.(turnaround time)
5. starvation을 막기 위해 주기적으로 낮은 우선순위의 큐에 있는 프로세스들을 가장 높은 우선순위의 큐로 이동시킨다.

4번의 과정을 통해 오래 실행된 프로세스는 이후에도 오래 실행될 것이라 예상하여 우선순위를 낮추게 되고, 따라서 현재까지 얼마 실행이 안된 프로세스들을 먼저 스케쥴링 할 수 있게 됩니다.

**Stride Scheduling Abstraction Design**
-----------------------------------------
deterministic resource proportional-share algorithm 중 하나인 lottery scheduling은 확률을 사용하기 때문에, 초반에는 프로세스가 요청한 만큼 점유율을 보장받지 못하고 일정 시간이 지나야 해당 점유율이 보장됩니다. 따라서, 스케쥴링이 되고 초반에는 fairness가 좋지 않은 문제가 있습니다. 하지만 stride scheduling은 stride와 pass의 개념을 사용함으로써 확정적인 방식으로 프로세스들에게 CPU 점유시간을 보장합니다.

#### Stride 큐 구조
우선순위 큐
  
#### 우선순위
pass(stride를 누적시킨 값으로, stride는 프로세스가 요청한 CPU 점유율에 반비례합니다. 요청한 점유율이 높을 수록 stride 값은 작으며, 이는 더 빈번한 스케쥴링의 대상이 됨을 의미합니다.) 

#### Operation
1. enqueue(SQ, p) : stride queue에 프로세스를 추가한다.
2. top(SQ) : 우선순위가 가장 높은 프로세스를 반환한다.
3. dequeue(SQ, p) : stride queue에서 프로세스를 삭제한다.
4. increase_key(SQ, p) : 프로세스의 pass 값을 해당 프로세스의 stride 값만큼 증가시킨다.

#### Scheduling Algorithm
1. pass 값이 가장 작은 프로세스를 선택한다.
2. 해당 프로세스의 pass 값에 stride 값을 더한다. 


**Combining MLFQ with Stride Scheduling Algorithm**
----------------------------------------------------
#### Limitation
1. stride queue에 속한 프로세스들은 최대 80% CPU time을 점유할 수 있다.
2. MLFQ에 속한 프로세스들은 최소 20% CPU time을 점유해야한다.
3. 프로세스는 일정한 CPU time 점유율을 요청할 때 시스템 콜을 호출 해야한다.

#### Key Algorithm
1. 프로세스가 생성되면 우선적으로 MLFQ에 위치하여 MLFQ scheduling 방식을 따른다.
2. 프로세스가 CPU 점유율을 요청하면 해당 프로세스는 stride queue로 넘어가 stride scheduling 방식을 따르게 되고,
스케쥴링은 MLFQ와 stride queue를 혼용하여 이루어지게 된다. 그리고 프로세스의 CPU time 점유율은 프로세스의 pass 값에 각각의 stride 값을 더하는 방식으로 보장된다.
3. stride queue에 속한 프로세스의 stride 값은 특정 수(e.g., 100)를 요청한 CPU time 점유율로 나눈 값으로 지정한다.
~~4. MLFQ에 속한 프로세스들에겐 남은 CPU time 점유율을 균등하게 나눈 값을 주고, 특정 수를 해당 값으로 나눈 값을 stride 값으로 지정한다.~~
4. MLFQ에 속한 프로세스들의 CPU time 점유율의 합을 20%로 고정하고, MLFQ에 속한 프로세스들을 하나의 프로세스로 간주한다. MLFQ의 점유율이 20%로 고정되었기 때문에, stride 값도 고정된다. 이렇게 하면 MLFQ에 속한 프로세스들의 stride 값을 매번 수정해주지 않아도 되며, 단 하나의 stride와 pass 값으로 MLFQ 스케쥴링을 다룰 수 있다. 
5. MLFQ와 stride queue가 혼용되는 상황에서 MLFQ에 들어오는 프로세스의 pass 값은 MLFQ의 pass 값과 stride queue에 속한 프로세스들의 pass 값 중 최소값으로 지정한다.
6. 각 큐에서 가장 우선순위가 높은 두 프로세스를 고르고, MLFQ의 pass 값과 해당 stride queue 프로세스의 pass 값 중 작은 값을 가진 프로세스를 선택하여 스케쥴링하고, pass 값에 stride 값을 더한다.

