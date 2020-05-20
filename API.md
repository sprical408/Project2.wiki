# Linux C Library API 명세
이번 프로젝트를 위해 필요한 라이브러리 함수는 stat, localtime이다. <br>
각 함수들의 사용법과 반환값을 살펴보면 다음과 같다. <br>

## API
`int stat(const char* path, struct stat* buf);` <br>
stat 함수는 파일 정보를 받아오는 함수이다. <br>
필요한 인자는 파일 경로와 파일의 정보가 들어가는 구조체 포인터로, stat의 자세한 구성은 다음과 같다.<br>
```
struct stat {
   dev_t st_dev; /* ID of device containing file */ 
   ino_t st_ino; /* inode */
   mode_t st_mode; /* protection */
   nlink_t st_nlink; /* hard links 수 */ 
   uid_t st_uid; /* user ID */
   gid_t st_gid; /* group ID */
   dev_t st_rdev; /* device ID
   off_t st_size; /* 전체 크기 */
   blksize_t st_blksize; /* I/O 블락 사이즈 */
   blkcnt_t st_blocks; /* 512B 단위 할당된 블락 수 */
   time_t st_atime; /* 마지막 접근시간 */
   time_t st_mtime; /* 마지막 수정시간 */ 
   time_t st_ctime; /* 마지막 상태변경시간 */ 
};
```
많은 맴버 변수를 가지고 있지만 이번 과제에서 필요한 것은 st_mtime과 st_blocks, 그리고 st_size이다. <br>


`struct tm* localtime(const time_t* timep);` <br>
localtime의 경우 파일 stat으로부터 얻은 st_mtime 값을 활용할 수 있도록 처리를 도와주는 함수이다. <br>
인자로 필요한 값은 time_t형 시간 정보값이다. <br>
이 함수는 tm 구조체를 반환하며 해당 구조체는 다음과 같이 구성된다.<br>
```
struct tm {
   int tm_sec; /* 초 */
   int tm_min; /* 분 */
   int tm_hour; /* 시간 */
   int tm_mday; /* 일 */ 
   int tm_mon; /* 월 */
   int tm_year; /* 연도 */
   int tm_wday; /* 요일 */
   int tm_yday; /* 1 월 1 일 부터 몇 일이 지났는지 */
   int tm_isdst; /* 서머 타임제를 실시하고 있는지 아닌지 */ 
};
```
이번 과제를 위해 필요한 맴버 변수는 tm_min, tm_hour, tm_mday, tm_mon이다. <br>

## 주의사항
localtime 함수를 사용할 때 반환되는 값이 정적인 구조체 포인터 값이라는 것에 유의하도록 한다. <br>
만약 해당 포인터 값을 그대로 사용할 경우 두번째 localtime 함수가 호출될 때 이전 포인터 값이 덮어 씌워지게 된다. <br>
따라서 만약 해당 반환값을 사용해야할 경우 따로 tm 구조체를 선언한 뒤 값을 복사하여 사용하도록 한다. <br>

[stackoverflow 참고](https://stackoverflow.com/questions/24026224/calling-time-in-c-changes-my-struct-tm)

