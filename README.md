<p align="center">
  <img src="./assets/profile-header-ink-coral.svg" alt="EunHye Yoo · Linux Systems &amp; Platform Operations" width="100%" />
</p>

<p align="center"><a href="./README.en.md">English</a> · <a href="https://app.notion.com/p/3dd1b198732a8059b1b1f2f410f08dc6">Notion · 인프라 실습 노트</a></p>

## 안녕하세요, 유은혜입니다

**RHEL 기반 OS 기술지원 엔지니어**입니다. Linux 서버의 설치와 설정을 검증하고, 장애가 발생하면 로그와 설정값을 대조해 네트워크·스토리지·서비스 중 어디에서 문제가 시작됐는지 살핍니다. 작업 과정은 다른 엔지니어가 재현할 수 있도록 명령어와 확인 결과를 남깁니다.

Linux 운영 경험을 바탕으로 구성 자동화와 컨테이너·가상화 플랫폼 운영을 공부하고 있습니다.

## 대표 프로젝트

### [OTTer Shield · 하이브리드 인프라 및 AWS 배포](https://github.com/team-blocks-lab/otter-shield)

<p>
  <img src="https://img.shields.io/badge/Sophos%20UTM-1B263B?style=flat-square&amp;logo=sophos&amp;logoColor=white" alt="Sophos UTM" height="24" />
  <img src="https://img.shields.io/badge/AWS-1B263B?style=flat-square&amp;logo=amazonwebservices&amp;logoColor=white" alt="AWS" height="24" />
  <img src="https://img.shields.io/badge/CloudFormation-415A77?style=flat-square" alt="CloudFormation" height="24" />
  <img src="https://img.shields.io/badge/EKS-415A77?style=flat-square&amp;logo=kubernetes&amp;logoColor=white" alt="EKS" height="24" />
  <img src="https://img.shields.io/badge/Linux-1B263B?style=flat-square&amp;logo=linux&amp;logoColor=white" alt="Linux" height="24" />
</p>

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" height="24" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" height="24" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React" height="24" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" height="24" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&amp;logo=postman&amp;logoColor=white" alt="Postman" height="24" />
</p>

5인 팀 프로젝트에서 PM을 맡고 캐나다 지사망, Store 개발·AWS 배포, 사내 게시판과 OTT 웹·API를 담당했습니다.

- **지사망** — Sophos UTM으로 네트워크 구역을 분리하고 IPsec VPN을 구성했습니다. [지사망·AWS 구축 기록](https://app.notion.com/p/3ff1b198732a81c19379cd1f5730afbe)
- **Store 배포** — GitHub Actions에서 이미지를 빌드해 ECR에 올리고 Argo CD로 EKS에 반영했습니다. 이미지 태그와 롤아웃을 확인하고 공개 HTTPS에서 모의 주문을 검증했습니다. [배포·주문 검증](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/m5-store/README.md)
- **사내 게시판 API** — 세션 로그인, 게시글 CRUD, 이미지 첨부를 구현했습니다. 로컬에서 미로그인 요청의 401 응답과 등록·수정·삭제의 DB 반영을 확인했습니다. [API 테스트 기록](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/m1-intranet/docs/TEST_REPORT.md)
- **OTT 영상 처리** — 웹·API에 영상 재생 권한과 한·영 자막을 연결했습니다. [화면·API 검증](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/README.md) · [Python·Gemini 자막 처리](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/m3-ott/ai-service/README.md)

### [Linux 3-Tier · 서버 분리와 통신 검증](https://github.com/Eunhye-yoo/fullstack-integration-lab/blob/main/02-linux-3tier/README.md)

<p>
  <img src="https://img.shields.io/badge/Linux-1B263B?style=flat-square&amp;logo=linux&amp;logoColor=white" alt="Linux" height="24" />
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&amp;logo=ubuntu&amp;logoColor=white" alt="Ubuntu" height="24" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React" height="24" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" height="24" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" height="24" />
</p>

Ubuntu VM에 React, Spring Boot API, MySQL을 분리 배치하고 별도 Linux 라우터에 NAT·DNAT를 구성했습니다. 애플리케이션 DB 계정의 접속 출발지를 API 서버로 제한하고, 브라우저의 CRUD 요청이 DB에 반영되는지 확인했습니다. [네트워크 구성·장애 기록](https://app.notion.com/p/3ed1b198732a815091d2e0030512f175)

### [EduPOP · 데이터 관리와 접근통제 검토](https://github.com/Eunhye-yoo/EduPOP)

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" height="24" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" height="24" />
  <img src="https://img.shields.io/badge/MyBatis-415A77?style=flat-square" alt="MyBatis" height="24" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" height="24" />
</p>

<p>
  <img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&amp;logo=thymeleaf&amp;logoColor=white" alt="Thymeleaf" height="24" />
  <img src="https://img.shields.io/badge/JavaScript-B89B00?style=flat-square&amp;logo=javascript&amp;logoColor=white" alt="JavaScript" height="24" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&amp;logo=chartdotjs&amp;logoColor=white" alt="Chart.js" height="24" />
</p>

Spring Boot·MyBatis로 반 관리, 강사·학생 배정, 성적 분석 기능을 구현했습니다. 반 데이터에 접근할 때 학원 소유권 검사가 적용되는 범위를 소스에서 비교했습니다. [담당 코드·검토 기록](https://github.com/Eunhye-yoo/EduPOP/blob/main/docs/access-control-review.md)

## 자격

- 네트워크관리사 2급
- 정보처리기사 필기 합격 · 리눅스마스터 2급 1차 합격
