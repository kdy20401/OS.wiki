**Process & Thread**
----------------
#### process
실행 중인 프로그램을 나타내는 abstraction. 프로세스는 생성시 OS를 통해 독립된 address space에 code, data, heap, stack 등의 자원들을 할당받는다. 

#### thread
프로세스 내부에 존재하는 하나의 독립적인 실행 흐름을 나타내는 abstraction. 프로세스 생성 시 스레드가 사용하는 대부분의 자원이 할당되므로 스레드는 light weight process라고도 불린다. 스레드는 기본적으로 프로세스의 code, data, heap을 공유하지만, 독립적인 실행을 위해 개별적으로 stack을 할당받는다.

#### context switch between processes 
프로세스 간의 context switch는 hardware의 timer interrupt 주기마다 일어나며, scheduler 정책에 따라서 프로세스를 선택 후, 해당 프로세스의 context를 복원함으로써 실행된다. 프로세스 간에는 공유하는 데이터가 없으므로, context switch의 overhead가 크다.  

#### context switch between threads
context를 저장하고 복원하는 메커니즘은 동일하나, 같은 프로세스 내의 스레드들은 address space를 공유하기 때문에 프로세스의 address space를 교체할 필요가 없어 overhead가 작다.

#### POSIX thread API
1. pthread_create : 스레드 생성시 사용하는 함수. 스레드에 id를 부여하고 인자로 넣어 준 스레드 루틴을 실행한다.  
2. pthread_exit : 스레드 루틴을 다 수행한 후 종료하기 위해서 사용하는 함수.
3. pthread_join : id에 해당하는 스레드의 종료를 기다리는 함수.


**Design Basic LWP Operations for xv6**
-------------------------------------
milestone2은 스레드 create, exit, join에 대한 함수를 유저에게 시스템 콜로 제공함으로써 xv6에 multi-thread programming 기능을 구현하는 것이다.
milestone1에선 스레드의 기본 연산을 디자인 하는 것이 목표이다.

#### Thread Control Block and Thread Table
xv6에는 프로세스 구조체와 프로세스 테이블을 통해 프로세스들이 사용하고 있는 자원 및 프로세스들의 상태를 저장하고 관리한다. 유사하게, 프로세스 내의 스레드들이 사용하는 자원과 상태 정보를 저장하기 위한 스레드 구조체를 정의하고 이를 프로세스 구조체에 추가해야 한다.

#### Thread API(system call)

##### 1. `thread_create`

스레드를 생성하는 함수. xv6에서 프로세스의 생성은 fork에 의해 이루어지고, 생성된 프로세스 내부에서 다시 light weight 프로세스를 생성한 것이 스레드이다. 스레드는 프로세스의 address space에서 개별적인 stack을 가지고 나머지 data는 공유한다. thread_create 호출 시 커널 영역으로 mode switch가 되면 우선 실행 가능한 스레드를 찾은 후 정보들을 초기화 한다. 그리고 allocuvm, clearpteu와 같은 함수들을 사용하여 프로세스의 adddress space에 stack을 할당한다. 마지막으로 xv6 calling convention에 따라 stack에 스레드 루틴과 인자를 저장하고, trap frame의 eip와 esp 값을 지정해 줌으로써, thread_cretae 함수 리턴 시 스레드 루틴을 수행할 수 있도록 한다.   

##### 2. `thread_exit`

스레드 루틴을 수행한 후 스레드를 종료하기 위한 함수. 스레드가 thread_exit 함수를 실행하면 스레드의 상태정보를 수정한다. 그리고 만약 자신을 기다리는 프로세스가 있으면 깨운다.

##### 3. `thread_join`
종료된 스레드의 정보를 처리 하기위한 함수. 특정 id 값을 가진 스레드의 종료를 기다리다가 해당 스레드가 종료됐음을 확인하면 스레드가 사용한 메모리를 반환 해준다. 만약 해당 스레드가 아직 종료되지 않았을 경우, 스레드가 종료될 때 까지 잠든다.

#### interaction with system calls in xv6
xv6는 multi-thread 환경을 지원하지 않기 때문에 thread API를 호출한 multi-thread 환경에서도 xv6에 원래 구현되어 있는 함수들이 오류없이 잘 실행되어야 한다.

#### interaction with MLFQ and stride scheduler
xv6의 기존의 프로세스 간의 context switch는 새로운 프로세스로 context switch 가 일어나기 까지 프로세스에서 스케쥴러로, 스케쥴러에서 새로운 프로세스로 총 두 번의 context switch가 일어난다. 하지만 스레드는 프로세스의 address space를 공유하기 때문에 프로세스 context switch보다 overhead가 적으므로 효율적인 구현이 필요하다. 구현은 trap 함수 내부에서 현재 실행 중인 프로세스가 자신의 time quantum을 다 소비했으면 프로세스 간의 context switch를 실행하고, 아직 time quantum이 남았다면 해당 프로세스 내의 스레드 간 Round Robin 방식의 context switch를 진행한다.


 

   



