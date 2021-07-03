**Implementing Sync System Call**
-----------------------------
xv6의 파일 시스템은 파일 쓰기 연산(transaction)이 종료(commit)되는 시점에 변경된 파일의 영속성(durability)를 보장합니다. 이는 (1)파일을 이루는 블록을 메모리 버퍼에서 수정, (2)로그 메모리 버퍼에 로그 기입, (3)디스크 상의 로그 섹션에 로그 쓰기, 그리고 (4)변경된 블록을 디스크 상의 블록 데이터 섹션에 쓰기 과정을 통해 이루어집니다. milestone1은 파일 쓰기를 버퍼상에서만 이루어지게 함으로써 성능을 올리는 것이 목표입니다. 대신, 파일을 쓰는 연산은 항상 영속성을 보장하지 않게 됩니다. 만약 버퍼에 충분한 가용공간이 없으면 버퍼 상에서 수정된 데이터를 디스크로 flush 해 주어야 합니다. 이를 위한 로직을 구현하고, 추가적으로 사용자가 호출한 write 시스템 콜의 영속성을 보장하기 위한 sync 시스템 콜도 구현합니다.


##### 1. `int sync(void)`
sync 함수는 안전하게 데이터를 디스크로 쓰기 위해 현재 commit 하고 있는 파일 시스템 연산들이 없을 때 수행됩니다. 안전하게 디스크 쓰기를 수행할 수 있으면 commit 함수를 호출하여 데이터를 flush 합니다. sync 함수가 리턴되었을 경우, 버퍼 상의 데이터들은 모두 디스크로 flush 된 것이고 데이터의 영속성이 보장됩니다.

 
##### 2. `int get_log_num(void)`
현재 로그 메모리 버퍼에 올라와 있는 로그의 개수인 log.lh.n 값을 반환합니다.

**Revising Write System Call**
--------------------------------
xv6에서 디스크에 쓰는 연산은 commit 함수에서 이루어지므로, 버퍼에 충분한 가용공간이 남아있을 때는 commit 함수를 호출하지 않도록 write 시스템 콜을 수정하였습니다. write 시스템 콜을 위한 end_op2 함수를 만들고, filewrite 함수의 end_op 함수와 교체하였습니다. end_op 함수와 end_op2 함수는 동일하나, commit 함수를 호출하는 조건이 다릅니다. end_op2 함수는 로그 버퍼상에 존재하는 로그의 개수(log.lh.n)가 특정 개수(LOGSIZE-10)보다 크면 commit 함수를 호출합니다. 즉, 남은 공간이 충분하지 않을 경우에만 데이터를 디스크로 flush 합니다.
(LOGSIZE-10으로 정한 이유는 하나의 쓰기 연산당 쓸 수 있는 최대 블록 개수인 MAXOPBLOCK이 10이고, 현재 로그의 개수가 LOGSIZE-10 보다 크면 즉 21개 이상이면, 다음 연산에서 LOGSIZE인 30을 넘을 수 있기 때문입니다.)   

**Expanding the maximum file size**
--------------------------------------
xv6의 최대 파일 크기를 증가시키기 위해서 inode에 포함되어 있는, 블록을 가리키는 데이터 구조를 확장하였습니다.
블록을 가리키는 direct, single indirect 기존 두 가지 방식에 double, triple indirect 구조를 추가함으로써
하나의 파일이 가질 수 있는 블록의 최대 개수는 140개에서 2113674개로 늘어납니다.
이에 따라, inode 구조체와 몇몇 상수 값들을 수정하고 새롭게 추가된 구조를 traverse 할 수 있도록 bmap, itrunc 함수를
수정하였습니다.
  

**Implementing the pread, pwrite system call**
-------------------------------------------------
읽거나 쓰려는 파일의 offset 값을 인자로 넘길 수 있는 pread, pwrite 시스템 콜을 구현하였습니다.
기존 xv6의 read, write 시스템 콜의 call path 상에 있는 함수인 fileread, filewrite 함수를 조금 수정한 filepread, filepwrite 함수를 만들어서
구현하였습니다. pread, pwrite 시스템 콜은 파일의 offset 값을 변화시키지 않습니다.


