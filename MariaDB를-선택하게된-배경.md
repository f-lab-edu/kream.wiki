# MariaDB
오픈소스의 관계형 데이터베이스 관리 시스템(RDBS), MYSQL과 동일한 소스코드를 기반
새로운 저장엔진인 aria 뿐만아니라 innoDB를 교체할 수 있는 XtraDB저장엔진을 포함

# 호환성
마리아DB는 MySQL과 소스코드를 같이 하므로 사용방법과 구조가 MySQL과 동일하다
GPL v2 라이선스를 따르는 순수한 오픈소스 프로젝트이기에 오라클로부터 자유롭다

# 성능
MySQL과 비교해 애플리케이션 부분 속도가 약 4~5천배 정도 빠르며, MySQL이 가지고 있는 모든 제품의 기능을 완벽히 구현하면서도 성능 면에서는 최고 70%의 향상을 보이고 있다.

# 기능
가상 컬럼 - 5.2에서 추가
Table 제거 - 5.2에서 추가
스토리지 엔진 지정 CREATE TABLE - 5.2에서 추가
GIS 기능 지원 - 5.3 이상
멀티 소스 리플리케이션 - 10.3 이상
SHOW EXPLAIN - 다른 쓰레드에서 작동되는 EXPLAIN 플랜 제시


# 왜 MariaDB를 선택했나?

- mysql enterprise에서만 thread pool사용가능하다

- mysql thread pool max갯수 제한 512개

- mariadb thread pollmax갯수제한 512개이상

- 10.2 이하 버전에서는 더 높은 확장성과 상세 튜닝 모니터링이 가능하도록 xtradb를 사용하였으나, 10.2 이상의 버전에서는 innodb의 성능이 xtradb를 따라잡을 수 있을정도로 개선이 되어 innodb를 사용

- 라이센스 비용의 절감


https://dev.mysql.com/doc/refman/8.0/en/mysql-enterprise-thread-pool.html
https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_thread_pool_size
https://mariadb.com/kb/en/thread-pool-system-status-variables/#thread_pool_max_threads
