## COSE341 Operating Systems(운영체제)

| 과제 | 주제 | 구현 내용 |
| --- | --- | --- |
| [Lab 01](xv6-proj1/) | System Calls | 프로세스의 nice value를 조회·변경하는 `getnice()`와 `setnice()`, 프로세스 정보를 출력하는 `ps()` System Call을 추가한다. |
| [Lab 02](xv6-proj2/) | Priority Scheduling | Ready Queue를 nice value 오름차순(동률이면 PID 내림차순)으로 유지하고, 우선순위 순서가 바뀔 때만 Scheduler를 실행한다. |
| [Lab 03](xv6-proj3/) | Copy-on-Write | `fork()` 시 부모와 자식이 Physical Page를 read-only로 공유한다. Reference Count를 추적해 쓰기 중 Page Fault가 발생하면 공유 중인 페이지만 복사한다. |
| [Lab 04](xv6-proj4/) | File System | Double Indirect Block Pointer를 추가해 최대 파일 크기를 140블록에서 16,523블록으로 늘리고, `bmap()`과 `itrunc()`에서 해당 블록을 할당·해제하도록 수정한다. |
