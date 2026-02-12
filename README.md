## Hi there 👋

<!--
**joinsik/joinsik** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

# 🚀 Backend & Search Engine Engineer

> **"수백만 건의 대규모 데이터를 효율적으로 정제하고, 초당 수백 건의 트래픽에도 안정적인 검색 경험을 제공합니다."**

Elasticsearch 기반의 통합 검색 시스템 및 고성능 인덱싱 파이프라인 설계에 특화된 백엔드 개발자입니다. 대규모 트래픽 환경에서의 성능 최적화와 장애 격리, 다국어 환경 대응에 강점이 있습니다.

---

## 🛠 Tech Stack
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-000000?style=for-the-badge&logo=fluentd&logoColor=white)

---

## 🎯 핵심 역량 (Core Achievements)

### 1️⃣ 대규모 트래픽 처리 및 검색 최적화
* **성능 극대화**: 다층 캐싱 전략(EhCache 오프힙 100MB) 구현으로 **검색 엔진 부하 70% 감소**.
* **안정적 운영**: 500 TPS 동시 접속 환경에서 **3초 이내 응답 SLA** 및 가용성 **99.9%** 달성.
* **인프라 설계**: Master-Slave DB 아키텍처 및 HikariCP 최적화(PreparedStatement 250개 캐싱).

### 2️⃣ 고성능 데이터 인덱싱 시스템 (Indexer)
* **색인 효율화**: 5,000건 단위 **Bulk Indexing** 및 비동기 병렬 처리 도입으로 **색인 속도 30% 향상**.
* **무중단 서비스**: Alias Switching 전략을 통한 **Zero-Downtime** 재색인 환경 구축.
* **메모리 최적화**: MyBatis Cursor Streaming을 활용하여 수백만 건 처리 시 **메모리 사용량 60% 절감**.

### 3️⃣ 글로벌 서비스 및 비즈니스 로직 통합
* **다국어 검색**: 한/영/중/일 4개 국어 지원 및 Nori 형태소 분석기 커스터마이징(부분 매칭 정확도 향상).
* **수익화 모델**: ACID 어트리뷰션 트래킹 기반 **키워드 광고 시스템** 및 전략적 노출 로직 개발.
* **MSA 통합**: Resilience4j/Hystrix 기반 **Circuit Breaker** 적용으로 8개 이상 마이크로서비스 간 장애 전파 차단.

---

## 📊 프로젝트 요약 (Project Summary)

| 프로젝트 | 핵심 역할 및 성과 | 주요 기술 |
| :--- | :--- | :--- |
| **Searcher API** | 통합 검색 랭킹 알고리즘 개발 및 캐싱 전략 수립 | Elasticsearch, Redis, Resilience4j |
| **Indexer-Dokdo** | 대용량 데이터 실시간 색인 파이프라인 구축 | Java, MyBatis, Lucene Nori |
| **Ad System** | 검색 결과 내 광고 삽입 및 수익 트래킹 로직 설계 | Spring Boot, MySQL |

---

## 💡 문제 해결 경험 (Problem Solving)

> **"N+1 쿼리 문제를 해결하여 DB 호출을 75% 줄이다"**
> 4개 언어 번역 데이터 조회 시 발생하는 병목 현상을 확인하고, 이를 단일 배치 쿼리와 COALESCE 함수를 활용한 로직으로 개편하여 시스템 성능을 획기적으로 개선했습니다.

> **"장애 전파 방지를 통한 시스템 안정성 확보"**
> 외부 API 장애가 전체 검색 서비스로 번지는 것을 막기 위해 Circuit Breaker 패턴을 도입, 실패율 20% 임계값 설정으로 99.9%의 서비스 업타임을 유지했습니다.

---

## 📫 Contact & Link
* **Blog**: [당신의 블로그 주소]
* **Email**: [당신의 이메일 주소]
* **LinkedIn**: [당신의 링크드인 프로필]

---
