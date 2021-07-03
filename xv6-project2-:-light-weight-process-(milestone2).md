**Process & Thread Structure**
----------------------------------
### Relationship between Process and Thread
기존 xv6는 실행 중인 프로그램을 proc 구조체를 사용하여 추상화 함으로써 CPU 가상화를 제공합니다. 즉, 프로그램을 나타내기 위한 단위가
proc 구조체이며, proc.c 파일을 중심으로 전체 소스코드에 걸쳐 proc 구조체를 사용하여 프로세스와 관련된 연산이 수행됩니다.

Light weight process를 구현하는 것은 하나의 프로세스가 여러 개의 실행 흐름을 가질 수 있도록 하는 것입니다. 프로세스는 최소 하나의 실행 흐름을 가져야 하며, thread API 중 thread_create를 호출 시 실행 흐름이 증가하고 이들을 번갈아 실행시키게 됩니다. 결국, 멀티스레드 환경에서 프로그램을 추상화하는 단위는 프로세스가 아니라, 조금 더 세분화된 하나의 실행 흐름 즉, 스레드가 됩니다. 멀티스레드를 사용하지 않는 경우에는 프로세스의 메인 스레드 하나가 실행 중인 프로그램을 추상화 하는 것으로 간주합니다.


### Process
```c
struct thdtable{
  struct spinlock lock;
  int nexttid;     
  struct thread threads[NTHREAD];
};

struct proc {
  uint sz;                     
  pde_t* pgdir;                
  int pid;                     
  struct proc *parent;         
  int killed;                  
  struct file *ofile[NOFILE];  
  struct inode *cwd;           
  char name[16];               
  int mlfqlev;                 
  int share;
  double stride;
  struct thread *masterthd;
  struct thread *curthd;
  struct thdtable thdtable;
  struct thdstack stack;
};
```
프로세스는 스레드들이 공유하는 자원들을 멤버로 가집니다. 대표적인 것이 페이지 디렉토리(pgdir) 입니다. 첫 번째 멤버 변수인 sz는 현재 프로세스가 사용하고 있는 유저 영역의 메모리의 최상단 주소를 가리킵니다. 즉, 프로세스는 현재 0부터 sz까지의 가상 메모리 주소를 사용하고 있는 것입니다. 그리고 스레드를 담고 있는 자료구조(thdtable)를 멤버로 가짐으로써 여러 실행 흐름들을 가질 수 있도록 합니다. 마스터 스레드(masterthd)는 첫번 째 스레드를 가리키며, curthd는 현재 실행 중인 스레드를 가리킵니다. 마지막 멤버변수인 stack은 스레드들이 사용하고 반환한 유저 스택의 주소를 저장하는 스택으로써, 스레드가 유저 메모리를 효율적으로 사용하도록 하기 위해 사용됩니다.


### Thread
```c
struct thread{
  int tid;                    
  struct proc *parent;         
  enum thdstate state;         
  struct context *context;    
  char *kstack;               
  struct trapframe *tf;        
  void *chan;                 
  void *retval;               
  uint sz;                    
};
```
Light weight process 라고 불리는 스레드는 프로세스 내에 존재하는 하나의 실행 흐름입니다. 스레드는 독자적인 실행을 위해, 기존의 xv6 proc 구조체에 속한 멤버들 중 최소한의 멤버들로 이루어져 있습니다. 예를 들면, 스레드의 상태(state), 스레드가 실행되고 있는 컨텍스트(context), 사용하는 커널스택과 트랩 프레임(kstack, trapframe) 등이 있습니다. sz는 스레드가 사용하는 유저스택의 밑바닥 주소를 담고 있습니다.  


**Thread API**
-----------------
기존 xv6에 thread API를 구현함으로써 멀티스레드 환경을 제공합니다. thread API는 3개의 시스템 콜로 구성됩니다. 

##### 1. `int thread_create(thread_t * thread, void * (*start_routine)(void *), void *arg)`
스레드를 생성하여 스레드 루틴(start_routine)을 수행하는 함수입니다. 스레드 루틴에 필요한 인자는 arg 변수를 통해 전달합니다. 스레드가 생성되면 thread에 해당하는 값에는 스레드 id가 설정됩니다. thread_create 함수가 실행되면,

첫째로, 상태가 UNUSED인 스레드를 선택 후 커널 스택을 할당해주고, 커널 스택에 트랩 프레임과 컨텍스트 정보들을 빌드합니다. 그리고 스레드가 해당 정보들에 접근할 수 있도록 스레드 구조체의 멤버 변수들을 초기화 시켜줍니다.

둘째로, 가상 메모리의 유저 영역에 유저스택을 할당해줍니다. 그리고 스택 오버플로우를 탐지할 수 있도록 유저스택 밑에 가드 페이지도 추가로 할당 해줍니다. 스레드가 사용할 유저 스택의 위치를 정하는 방법은 두 가지 입니다. 일반적으론 현재 해당 스레드를 포함하는 프로세스가 사용 중인 가상 메모리의 끝 지점을 선택합니다. 즉, 프로세스의 멤버 변수인 sz 값 위에 유저 스택을 할당하는 것입니다. 하지만, thread_create 함수가 아주 많이 호출된다면, 스레드 유저 스택을 할당하다가 특정 경계(KERNBASE)를 넘어버리는 문제가 생길 수 있습니다. 이를 방지하기 위해, 스레드의 유저 스택을 할당 하기 전에 스택을 확인합니다. 이 스택은 프로세스마다 가지고 있으며, proc 구조체의 stack 멤버로 접근할 수 있습니다. 스택에는 thread_join에 의해 완전히 종료된 스레드가 사용 했었던 유저 스택의 주소가 저장되어 있습니다. 즉, 스택에 값이 존재 한다면 해당 주소값에 다시 스레드 유저 스택을 할당함으로써 유저 영역의 메모리를 효율적으로 사용할 수 있습니다.  

셋째로, 새롭게 할당된 스레드는 유저 영역으로 mode switch 되었을 때 스레드 루틴(start_routine)을 수행하여야 하기 때문에, 트랩 프레임의 eip 값에 스레드 루틴의 주소를 저장합니다. 그리고 방금 할당한 유저 스택을 트랩 프레임의 esp 값에 저장함으로써 스레드 루틴 수행 시 해당 유저 스택을 사용하도록 합니다. 마지막으로, 해당 스레드의 상태를 RUNNABLE로 바꿈으로써 스케쥴러에 의해 스케쥴링 될 수 있도록 합니다.  


##### 2. `void thread_exit(void *retval)`
스레드 루틴을 끝낼 때 호출하는 함수로써, retval 변수에 리턴할 값을 담은 후 스레드를 종료합니다.
thread_exit 함수가 실행되면, 우선 thread_join을 통해 자신이 종료되기를 잠자며 기다리는 마스터 스레드가 있으면, 마스터 스레드의 상태를 RUNNABLE로 바꿈으로써 이후에 깨어날 수 있도록 만들어 줍니다. 그리고 자신의 상태를 ZOMBIE로 만들고, retval에 리턴 값을 넣어 준 뒤 sched2 함수를 호출하여 스케쥴러를 호출합니다. 이후에 마스터 스레드가 스케쥴러에 의해 다시 실행되면, ZOMBIE 상태가 된 스레드를 처리하게 됩니다.  


##### 3. `int thread_join(thread_t thread, void **retval)`
해당 thread 값 즉, 스레드 id에 해당하는 스레드가 종료하면 해당 스레드가 사용했던 자원들을 반환합니다. retval 변수를 통해 스레드 루틴 종료 시에 thread_exit 함수의 인자로 넣어 준 리턴 값에 접근 할 수 있습니다. thread_join 함수가 실행되면,

스레드 id가 thread인 스레드의 상태가 ZOMBIE라면 즉, thread_exit 함수를 호출하여 종료했다면 해당 스레드가 사용한 자원들을 반환합니다. 커널 스택과 유저 스택을 반환하고 스레드의 상태를 UNUSED로 바꾸어 줍니다. 그리고 스레드가 사용했었던 유저 스택의 주소를 스택에 저장 함으로써 이후에 thread_create를 호출하여 새로운 스레드를 할당 시, 그 스레드가 해당 주소에 유저 스택을 할당 하도록 합니다. 이렇게 사용 했었던 유저 스택의 주소 값을 스택(thdstack)에 따로 저장하는 이유는 thread_create 함수 설명 시에도 언급했지만, 유저 메모리를 효율적으로 사용하기 위함입니다. 이 과정에서 추가적인 작업이 필요한데, 이전에 사용 했었던 유저 스택이 매핑 되어 있었던 물리 메모리에 다시 접근하는 것을 막기 위해서, TLB를 flush 해야합니다. 이를 위해, lcr3 함수를 호출합니다.

반면 스레드 id가 thread인 스레드의 상태가 ZOMBIE가 아니라면, sleep2 함수를 호출하여 해당 스레드가 종료하기를 기다리기 위해 잠을 자게 됩니다. 그 스레드가 thread_exit 함수를 호출 후, 마스터 스레드의 상태를 RUNNABLE로 변경 함으로써 이후에 스케쥴링 되어 잠에서 깨어나게 되고 자원을 반환합니다.    

**Interaction with MLFQ Scheduling**
--------------------------------------
### Context Switch
멀티스레드 환경이 적용된 상황에서 MLFQ 스케쥴링 기반의 context switch는 프로세스 간 context switch와 스레드 간 context switch 두 가지로 나뉘도록 하였습니다. 둘 다 trap 함수 내에서 전자는 sched 함수를 통해, 후자는 sched2 함수를 통해 진행됩니다.

#### 1. context switch between processes

현재 실행 중인 프로세스의 스레드의 context에서 다른 프로세스의 RUNNABLE한 스레드의 context로 switch하는 과정입니다. 현재 실행 중인 프로세스가 MLFQ에서 몇 번째 레벨의 큐에 위치하는 지 파악 후, 해당 큐의 tick 값과 timeslice 값을 통해 프로세스 간 context switch를 결정합니다. 그리고 sched 함수를 거쳐 scheduler 함수에서 RUNNABLE한 스레드를 찾은 후, 상태를 RUNNING으로 바꾼 후 해당 스레드의 context로 switch 합니다. project1과 다른 점은 MLFQ에서 상태가가 RUNNABLE한 프로세스가 아닌 RUNNABLE한 스레드를 찾는 다는 것입니다.

(테스트를 해보던 중, MLFQ 순회를 다 마쳤음에도 RUNNABLE 스레드가 하나도 없는 현상이 존재하였습니다. 프로세스 간 context switch는 yield 함수를 통해 이루어지고, yield 함수에서 프로세스의 현재 실행 중인 스레드의 상태를 RUNNABLE로 변경 후 sched 함수를 호출하는 흐름이기 때문에 이 현상이 이해가지 않았습니다. 디버깅을 통해 이 현상은 해당 스레드의 상태는 sleep 함수가 호출되어 RUNNABLE에서 SLEEPING으로 변경이 되어서 발생한다는 것은 파악하였지만 sleep 함수의 호출 지점은 파악하지 못했습니다. 결국 MLFQ를 순회하다가 프로세스의 현재 스레드의 상태가 SLEEPING인 경우에 그 프로세스의 다른 스레드 중 RUNNABLE한 스레드가 있는 지 까지 확인하는 로직을 추가하여서 구현을 하였습니다. 이 과정이 selectmlfqp 함수에 있습니다.)

#### 2. context switch between threads
현재 실행 중인 프로세스의 스레드의 context에서 동일한 프로세스 내의 다른 RUNNABLE한 스레드의 context로 switch하는 과정입니다. 두 스레드는 동일한 가상 메모리에 위치하므로, 페이지 디렉토리를 변경할 필요없기 때문에 context switch가 light-weight 합니다. trap 함수 내부에서 스레드간 context switch를 결정한 후 yield2 함수를 호출하여 진행하게 됩니다. 이때, yield2 함수를 호출하기 전에 tick 정보들을 증가시켜 주어야 합니다. 왜냐하면 스레드간의 context switch는 기존의 scheduler 함수를 거치지 않기 때문에 tick 정보를 따로 갱신해야 하기 때문입니다. yield2 함수에서 스레드의 상태를 RUNNABLE로 설정 후 sched2 함수를 호출합니다.

sched2 함수 내부에서 스레드들을 저장해 둔 스레드 테이블(thdtable)을 순회하다가 RUNNABLE한 스레드를 찾으면, TSS 레지스터에 해당 스레드의 커널 스택의 정보를 저장 후 switch 합니다. 스레드 테이블을 한 번 순회했는데 RUNNABLE한 스레드를 찾지 못하면 기존 xv6의 scheduler 함수처럼 RUNNABLE한 스레드가 발견될 때 까지 무한루프를 돌게 됩니다. 만약 프로세스에 하나의 마스터 스레드만 존재하는 경우엔 자신을 제외한 모든 스레드들이 RUNNABLE하지 않기 때문에 다시 마스터 스레드를 실행하기 위해 그냥 리턴하게 됩니다.

### MLFQ Policy
project2는 project1과 조금 다른 MLFQ 정책을 적용합니다. 스레드 간의 원할한 context switch를 위해서 time quantum, time allotment 그리고 priority boosting 주기의 tick 값이 변경되었습니다.

* 각 레벨의 큐는 Round Robin policy를 따르며, 각기 다른 time quantum을 가진다. 
    *  level 0 queue : 5 tick
    *  level 1 queue : 10 tick
    *  level 2 queue : 20 tick      
   
                        
* 각 레벨의 큐는 각기 다른 time allotment를 가진다.
    - level 0 queue : 20 tick
    - level 1 queue : 40 tick

* starvation을 막기 위해 200 tick 주기로 priority boosting을 한다.


**Interaction with System Calls in XV6**
------------------------------------------
멀티스레드 환경에서도 xv6가 제공하는 기존 시스템 콜들이 적절히 동작하도록 시스템 콜들 중 일부를 수정하였습니다.

#### 1. fork
여러 스레드가 fork 시스템 콜을 호출하면 기존 xv6의 fork 함수와 유사한 방식으로 새로운 프로세스를 생성합니다. 이 프로세스는 스레드의 가상 주소 공간을 복사하여 사용하게 됩니다.

#### 2. sbrk
여러 스레드가 sbrk 시스템 콜을 호출하면 각 스레드들이 요청한 크기만큼, 메모리가 서로 겹치지 않도록 알맞게 할당되어야 합니다. 이를 위해, lock을 사용합니다.

#### 3. sleep
여러 스레드가 sleep 시스템 콜을 호출하면 넣어 준 인자 값에 비례하여 각각 잠에 듭니다. 기존 xv6의 wakeup1 함수에서, 각 프로세스가 생성한 스레드들을 순회하며 깨울 스레드를 찾은 후, 상태를 RUNNABLE로 바꾸어 줌으로써 이후에 해당 스레드가 깨어나게 됩니다. 