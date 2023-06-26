💿 Redis를 이용한 캐시 관리
---

### 💌 편지 전송 시 @Cacheable 어노테이션을 사용하여 회원 목록 조회

<img width="419" alt="cacheable" src="https://github.com/selab-hs/glass-bottle/assets/71416769/443f9a81-9fe6-44bf-b38b-60a76a44b1cb">

Redis Cache에 정보가 있을 경우 해당 데이터를 조회해서 가져온다.  
반면에, Redis Cache에 정보가 없을 경우 DB에 가서 해당 데이터를 가져온다.  
그리고 캐시에 저장한다. 캐시의 유효 시간은 5분으로 설정해놓았다.

#

### 👉 처음 데이터를 조회했을 경우

<img width="488" alt="redis test 1" src="https://github.com/selab-hs/glass-bottle/assets/71416769/1e0f07f0-a99b-4078-ac9d-829a05e2f5df">

캐시에 데이터가 없는 상태다.  
DB에 직접 접근하여 데이터를 가져온다. 480ms로 시간이 오래 걸린다.

#

### 👉 두 번째로 데이터를 조회했을 경우

<img width="489" alt="redis test 2" src="https://github.com/selab-hs/glass-bottle/assets/71416769/03bf3dc6-d8ed-4f42-997f-e06fa6f0d7e2">

레디스 캐시에서 데이터를 가져온다.  
시간이 55.8ms로 크게 단축되었다.

<img width="568" alt="redis test 3" src="https://github.com/selab-hs/glass-bottle/assets/71416769/606db557-7663-4222-b127-73050f68fcbf">

레디스에서 key를 조회해 보면 **targetUsers::2**가 존재하는 것을 확인할 수 있다.  
(targetUsers는 위에서 설정한 value, 2는 key = "#mbtiId"를 뜻한다.)