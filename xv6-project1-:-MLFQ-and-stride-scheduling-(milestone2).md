**xv6 project1 milestone2**
-------------------------
milestone1의 abstract design을 바탕으로 MLFQ and stride scheduling을 구현합니다.


**Implementation Specification**
---------------------------
#### MLFQ 정책
* MLFQ는 Round Robin policy를 적용한 3-level queue로 구성되어 있다. level이 작을 수록 우선순위가 높다.

* 각 레벨의 큐는 Round Robin policy를 따르며, 각기 다른 time quantum을 가진다. 
    *  level 0 queue : 1 tick
    *  level 1 queue : 2 tick
    *  level 2 queue : 4 tick      
   
                        
* 각 레벨의 큐는 각기 다른 time allotment를 가진다.
    - level 0 queue : 5 tick
    - level 1 queue : 10 tick

* starvation을 막기 위해 100 tick 주기로 priority boosting을 한다.
* MLFQ는 최소 20%의 CPU 점유율을 보장해야한다.

#### Stride Queue 정책
* 프로세스가 특정 CPU 점유율을 요청하려면, set_cpu_share 시스템 콜을 호출 해야한다. 
* 프로세스는 처음 생성되면 MLFQ로 들어가고, set_cpu_share 함수를 호출 했을 때만 stride queue에 들어간다.
* stride queue에 있는 프로세스들의 CPU 점유율의 합은 최대 80%이다.

**MLFQ Implementation**
---------------------------------
```c
struct {
    struct queue queues[LEVEL];
    int tick;
    int size;
    double pass;
    double stride;
} mlfq;

struct queue{
    struct mlfqnode arr[NPROC];
    int head; 
    int tail;
    int level;
    int procnum;
    int tick;
    int timeslice;
    int timeallotment;
};

```
#### MLFQ 구조 
3-level 배열 기반 큐 (scheduler 함수가 속한 커널 영역에서는 유저 영역의 malloc 함수를 사용할 수 없기 때문에 배열 기반으로 구현)



```c
struct mlfqnode {
    struct proc *p;
    int tick;
};
```
#### Data
MLFQ의 각 레벨의 큐에 들어가는 data는 프로세스와 해당 프로세스가 MLFQ에 얼마동안 존재했는지 나타내는 값인 tick을 가지는 구조체이다.

#### Operation
1. `void enqueue1(struct proc *p)` : allocproc 함수를 통해 프로세스가 생성되면 MLFQ에 프로세스를 추가하기 위해 사용되는 함수.
2. `void enqueue(struct proc *p, int level, int tick)` : 프로세스를 MLFQ의 특정 레벨에 있는 큐로 추가한다. 프로세스를 특정 레벨의 큐로 옮길 때 사용된다.
3. `struct proc* dequeue(struct queue *q)` : 특정 레벨의 큐의 top에 있는 프로세스를 삭제한다.
4. `void updatemlfq(int level)` : MLFQ 정책에 따라 프로세스들을 재배치 시킨다.
5. `struct proc* selectmlfqp(void)` : MLFQ에서 가장 높은 우선순위가 높고 runnable한 프로세스를 선택한다.



**Stride Queue Implementation**
----------------------
```c
struct {
    struct strideqnode arr[NPROC+1];
    int size;
}strideq;
```

#### Stride Queue 구조
pass를 비교 값으로 가지는 min heap

```c
struct strideqnode {
    struct proc *p;
    double pass;
};
````
#### Data
프로세스와 해당 프로세스의 pass 값을 가지는 구조체

#### Operation 
1. `int push(struct proc *p, double pass)` : stride queue에 프로세스를 추가한다.
2. `struct proc* pop(void)` : stride queue의 top에 있는 프로세스를 삭제한다.
3. `void updatestrideq(void)` : stride queue의 top에 있는 프로세스가 다음 스케쥴링의 대상으로 결정되었을 때 호출되는 함수로써, 해당 프로세스를 pop 하고 pass 값을 stride 값 만큼 증가시킨 후 다시 stride queue에 push 한다.
4. `struct proc* selectstrideqp(void)` : stride queue에서 가장 우선순위가 높고 runnable한 프로세스를 선택한다.
5. `int set_cpu_share(int share)` : 프로세스가 특정 CPU 점유율을 보장받기 위해 호출하는 시스템 콜. stride scheduling의 최대 점유율인 80%를 넘지 않는 선에서, 요청한 점유율에 반비례하는 stride 값을 부여해준다. pass 값은 mlfq의 pass 값과, stride queue에 속한 runnable한 모든 프로세스의 pass 값 중 최소값으로 부여한다.



**MLFQ and Stride Scheduling Implementation**
-----------------------------------------
프로세스가 특정 CPU 점유율을 보장받기 위해 set_cpu_share 함수를 호출하여 stride queue에 들어가게 되면 이제 스케쥴링은 MLFQ와 stride queue가 혼합되어 이루어집니다. **stride scheduling의 CPU 점유율은 MLFQ의 최소 점유율인 20%를 보장한다는 전제하에, 요청한 점유율보다 더 많은 점유율을 보장 받을수도 있도록 구현하였습니다. 하지만 당연하게도, 요청한 점유율보다 더 적은 점유율을 보장받진 않습니다**.(MLFQ의 CPU share를 20%로 고정했기 때문) 

#### Operation
`struct proc *selectproc(void)` : MLFQ와 stride queue에서 우선순위가 높고 state가 runnable한 프로세스를 선택한다.

#### MLFQ and stride scheduling algorithm
1. scheduler 함수 내부에서, MLFQ 혹은 stride queue에서 runnable한 프로세스를 찾기 위해 selectproc 함수를 호출한다.
2. selectproc 함수 내부에서, selectmlfqp 함수와 selectstrideqp 함수를 호출하여 MLFQ와 stride queue에서 우선순위가 가장 높고 runnable한 프로세스를 선택한다.
3. MLFQ 프로세스만 존재한다면 MLFQ 정책에 따라 프로세스들을 재배치 시키고, pass 값을 증가시킨 후, 해당 프로세스를 스케쥴링한다.
4. MLFQ 프로세스와 stride queue 프로세스가 둘 다 존재한다면, MLFQ 자체의 pass 값과 stride queue 프로세스의 pass 값을 비교하여 둘 중 하나만 선택한다. 만약 전자가 작다면 MLFQ 정책에 따라 프로세스들을 재배치 시키고, mlfq의 pass 값을 증가시킨다. 반대로 후자가 작다면, 해당 프로세스를 pop 하여 pass 값을 stride 값 만큼 증가시킨 후 stride queue에 push 한다.
5. 선택된 프로세스를 스케쥴링한다.

프로세스가 종료하기 위해 exit 시스템 콜을 호출하면 해당 프로세스가 CPU 점유율을 요청했는지 확인 후, 요청했었으면 점유율을 반납한다.

**Test Scenario**
--------------
새로 구현한 스케쥴러의 성능을 확인하기 위하여 다양한 process 실행 시나리오를 설정하고 실행해 보았습니다. (test_scheduler.c 파일을 통해 시나리오를 수정 및 실행)

**Test Scenario 1** : 프로세스 4개 실행, 요청 점유율 : 30%
1. test_stride(10%)
2. test_stride(20%)
3. test_mlfq(MLFQ_LEVCNT) // getlev 시스템 콜을 통해 현재 mlfq에 위치한 큐 레벨을 계산하도록 함
4. test_mlfq(MLFQ_NONE)   // 오직 cnt 값만 증가시킴

![scenario1](https://user-images.githubusercontent.com/56217002/124084221-b95a2700-da89-11eb-8ff1-d84ece9628d4.PNG)




**Result**
*  cnt : total : 210041,  stride : 132347,  mlfq : 77694
*  CPU share : stride : 63%,  mlfq : 37%

**Test Scenario 2** : 프로세스 4개 실행, 요청 점유율 : 100%
1. test_stride(50%)
2. test_stride(50%)
3. test_mlfq(MLFQ_LEVCNT)
4. test_mlfq(MLFQ_NONE)

![scenario2](https://user-images.githubusercontent.com/56217002/124084721-3e454080-da8a-11eb-95be-e048eb2e5310.PNG)


**Result**
*  요청 점유율이 80%가 넘으므로 예외처리되고 프로세스 하나만 stride scheduling을 따른다.
*  cnt : total : 191361,  stride : 135198,  mlfq : 56165
*  CPU share : stride : 70%,  mlfq : 30%

**Test Scenario 3** : 프로세스 6개 실행, 요청 점유율 : 80%
1. test_stride(20%)
2. test_stride(20%)
3. test_stride(20%)
4. test_stride(20%)
5. test_mlfq(MLFQ_LEVCNT)
6. test_mlfq(MLFQ_NONE)

![scenario3](https://user-images.githubusercontent.com/56217002/124084737-41403100-da8a-11eb-89c6-aa96452e7cb9.PNG)


**Result**
*  cnt : total : 211498,  stride : 164486,  mlfq : 47012
*  CPU share : stride : 78%,  mlfq : 22%

**Test scenario 4** : 프로세스 4개 실행, 요청 점유율 : 30%
1. test_stride(10%)
2. test_stride(20%)
3. test_mlfq(MLFQ_YIELD_LEVCNT) // 프로세스가 실행되면 cnt 증가 후 yield
4. test_mlfq(MLFQ_NONE)

![scenario4](https://user-images.githubusercontent.com/56217002/124084754-4309f480-da8a-11eb-9215-032f2fe19fa6.PNG)


**Result**
*  cnt : total : 233517,  stride : 171417,  mlfq : 62106
*  CPU share : stride : 73%,  mlfq : 27%

**Test Scenario 5** : 프로세스 4개 실행, 요청 점유율 : 30%
1. test_stride(10%)
2. test_stride(20%)
3. test_mlfq(MLFQ_YIELD_LEVCNT)
4. test_mlfq(MLFQ_YIELD_LEVCNT)

![scenario5](https://user-images.githubusercontent.com/56217002/124084758-44d3b800-da8a-11eb-9303-59b3b8e1b0ed.PNG)


**Result**
*  cnt : total : 226929,  stride : 224949,  mlfq : 1980
*  모든 mlfq 프로세스가 선택될 때 마다 yield 함수를 호출하므로, cnt 값은 작게 나오는 경우이다. CPU share은 최소 20%가 보장된다.

test scenario 들을 통해, 프로세스가 MLFQ에 머물렀던 빈도가 MLFQ의 큐 레벨이 높을수록(우선순위가 낮을수록) 높다는 것과 MLFQ 프로세스들의 최소 CPU 점유율인 20%를 만족한다는 것을 알 수 있습니다. 또한, stride queue 프로세스들이 요청한 CPU 점유율이 보장되고, 그들 간의 점유율 비율이 큰 오차없이 맞다는 것도 확인할 수 있습니다.


**TODO**
---------
stride queue only workload에서 문제가 생기는 것을 발견하였습니다.

**Test Scenario** : 프로세스 2개 실행, 요청 점유율 : 30%
1. test_stride(10%)
2. test_stride(20%)

test scenario를 다음과 같이 생성하면, 프로세스가 스케쥴러에게 선택되지 않는 문제를 확인하였습니다. 이러한 문제가 발생하는 상황은 다음과 같습니다. MLFQ에 sleeping 프로세스는 있지만 runnable한 프로세스가 없고, stride queue에만 프로세스가 존재합니다. 이 상태에서
스케쥴링 시에 stride queue에서 프로세스를 선택하고, 해당 프로세스의 pass 값을 증가시킵니다. stride queue의
프로세스의 pass 값이 증가하다가, MLFQ 프로세스(mlfq.pass)의 pass 값보다 커지면, 이후에는 stride queue에서
프로세스를 선택하지 못하게 되어 스케쥴링이 되지 않습니다. 이를 해결하기 위해, stride queue 프로세스를 선택하는 함수(selectstrideqp)에 stride queue에만 프로세스가 존재할 때에도 프로세스를 선택할 수 있도록 하는 로직을 추가해야 합니다. 혹은, MLFQ에 runnable 프로세스가 존재하지 않아도 MLFQ의 pass 값을 증가시킴으로써 stride queue 프로세스가 선택될 수 있도록 해야 합니다.





