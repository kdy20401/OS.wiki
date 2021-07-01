**xv6 project1 milestone1**
===========================
project1은 기존의 xv6 스케쥴러를 stride scheduling 기법을 탑재한 MLFQ 스케쥴러로 바꾸는 것이다. 우선 milestone1의 목표는 추상화 레벨(abstraction level)에서 스케쥴러를 디자인하는 것이다.
*  MLFQ : Multi-Level Feedback Queue의 약자로, 효율적인 프로세스 스케쥴링을 위해 사용되는 자료구조.
*  stride scheduling : 프로세스가 일정한 CPU time을 점유하도록 하기 위한 결정론적인 비례지분 스케쥴링 기법(deterministic resource proportional-share algorithm).

**MLFQ Abstraction Design**
================
디자인 철학 : 프로세스의 과거의 cpu 점유 시간을 바탕으로 앞으로의 예상 동작시간을 예측한다.

MLFQ 구조 : 3-level 연결리스트 기반 큐

Data : 프로세스(struct proc*)

Operation :
1. enqueue(MLFQ, p) : MLFQ에 프로세스를 추가한다.
2. top(MLFQ) : MLFQ에서 우선순위가 가장 높은 프로세스를 반환한다.
3. dequeue(MLFQ, p) : MLFQ에서 프로세스를 삭제한다.
4. decrease(MLFQ, p) : 프로세스를 현재 속한 큐보다 한 단계 우선순위가 낮은 큐로 이동시킨다.
5. boost(MLFQ) : 우선순위가 낮은 프로세스들을 가장 우선순위가 높은 큐로 이동시킨다.    
6. isEmpty(MLFQ) : MLFQ내 프로세스의 존재 여부를 반환한다.


MLFQ attribute:
1. response time 향상을 위해, 우선순위가 높을수록 큐는 더 작은 time slice를 가진다.
2. turnaround time 향상을 위해, 프로세스가 일정 CPU 시간 이상을 사용하면 우선순위가 내려갈 수 있도록 큐마다 각기 다른 time allotment를 가진다.

Scheduling Algorithm:
1. 동일한 level의 큐에 있는 프로세스 간에는 Round Robin 방식으로 선택한다.
2. 다른 level의 큐에 있는 프로세스 간에는 우선순위가 높은 큐에 있는 프로세스를 선택한다(turnaround time 향상).
3. starvation을 막기 위해 주기적으로 낮은 우선순위의 큐에 있는 프로세스들을 가장 높은 우선순위의 큐로 이동시킨다.
4. 현재 위치한 큐에서 해당 큐의 time allotment보다 더 많은 CPU 시간을 사용했다면 프로세스를 한 단계 낮은 우선순위의 큐로 이동시킨다.


**Stride Scheduling Abstraction Design**
==========================
디자인 철학 : 확정적인 방식으로 프로세스들에게 CPU 점유시간을 보장한다.

Stride 구조 : 우선순위 큐
  
우선순위 : pass(stride를 누적시킨 값으로, stride는 프로세스가 요청한 CPU 점유율에 반비례한다. 요청한 점유율이 높을 수록 stride 값은 작으며, 이는 더 빈번한 스케쥴링의 대상이 됨을 의미한다) 

Operation :
1. enqueue(SQ, p) : stride queue에 프로세스를 추가한다.
2. top(SQ) : 우선순위가 가장 높은 프로세스를 반환한다.
3. dequeue(SQ, p) : stride queue에서 프로세스를 삭제한다.
4. increase_key(SQ, p) : 프로세스의 pass 값을 해당 프로세스의 stride 값만큼 증가시킨다.

Scheduling Algorithm:
1. pass 값이 가장 작은 프로세스를 선택한다.
2. 해당 프로세스의 pass 값에 stride 값을 더한다. 


**Combining MLFQ with Stride Scheduling Algorithm**
===================================================
Limitation :
1. stride queue에 속한 프로세스들은 최대 80% CPU time을 점유할 수 있다.
2. MLFQ에 속한 프로세스들은 최소 20% CPU time을 점유해야한다.
3. 프로세스는 일정한 CPU time 점유율을 요청할 때 시스템 콜을 호출 해야한다.

Key Algorithm :
1. 프로세스가 생성되면 우선적으로 MLFQ에 위치하여 MLFQ scheduling 방식을 따른다.
2. 프로세스가 CPU 점유율을 요청하면 해당 프로세스는 stride queue로 넘어가 stride scheduling 방식을 따르게 되고,
스케쥴링은 MLFQ와 stride queue를 혼용하여 이루어지게 된다. 그리고 프로세스의 CPU time 점유율은 프로세스의 pass 값에 각각의 stride 값을 더하는 방식으로 보장된다.  
3. stride queue에 속한 프로세스의 stride 값은 특정 수(e.g., 100)를 요청한 CPU time 점유율로 나눈 값으로 지정한다.
4. MLFQ에 속한 프로세스들에겐 남은 CPU time 점유율을 균등하게 나눈 값을 주고, 특정 수를 해당 값으로 나눈 값을 stride 값으로 지정한다.  
5. MLFQ와 stride queue가 혼용되는 상황에서 MLFQ에 들어오는 프로세스의 pass 값은 MLFQ와 stride queue에 속한 프로세스들의 pass 값 중 최소값으로 지정한다.
6. 각 큐에서 가장 우선순위가 높은 두 프로세스 중에서 pass 값이 작은 프로세스를 선택하여 스케쥴링하고, 해당 프로세스의 pass 값에 stride 값을 더한다.

