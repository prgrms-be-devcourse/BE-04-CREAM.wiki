<h1>Jenkins</h1>
<ul>
<li>다수 언어의 조합과 소스코드 Repository에 대한 지속적인 통합과 지속적인 배포를 무료로 제공한다.</li>
<li>Jenkins는 일상적인 개발 작업을 자동화할 뿐 아니라 Pipeline을 사용해 거의 모든 언어의 조합과 소스코드 Repository에 대한 지속적인 통합과 지속적인 전달 환경을 구축하기 위한 간단한 방법을 제공한다.</li>
<li>사용자가 구축할 수 있는 것보다 더 빠르고 강력하게 빌드, 테스트 그리고 배포 도구 등 체인 전체를 통합할 수 있는 방법을 제공해준다.</li>
</ul>
</br>
<h3>장점</h3>
<ol>
<li>프로젝트의 표준 컴파일 환경에서 컴파일 오류 검출</li>
<li>자동화 테스트 수행</li>
<li>코딩 규약 준수여부 체크</li>
<li>프로파일링을 통해 소스 변경에 따른 성능의 변화 감시</li>
<li>테스트 환경에 대한 배포 작업</li>
<li>개발 업무를 도와주는 많은 플러그인을 가지고 있음</li>
</ol>

---

<h1>Github Actions</h1>
<ul>
<li>Github 저장소를 기반으로 소프트웨어 개발 Workflow를 자동화 할 수 있는 도구입니다.</li>
<li>Github에서 직접 제공하는 CI/CD 도구이다.</li>
<li>Workflow는 Github저장소에서 발생하는 build, test, package, release, deploy 등 다양한 이벤트를 기반으로 직접 원하는 Workflow를 만들 수 있다.</li>
<li>Workflow는 Runners라고 불리는 Github에서 호스팅하는 Linux, macOS, Windows 환경에서 실행된다.</li>
<li>Github 마켓 플레이스에는 여러 사람이 공유한 Workflow는 찾을 수 있으며, 자신이 직접 만들어서 공유할 수도 있다.</li>
</ul>
<h3>장점</h3>
<ol>
<li>다른 CI툴과는 달리 별다른 복잡한 절차 없이 Github을 통해 사용할 수 있다.</li>
<li>Workflow 복제가 용이하다.</li>
<li>Github와 통합</li>
<li>모든 언어 어플리케이션 빌드, 테스트 및 배포</li>
</ol>

---

<h1>Jenkins vs Github Actions</h1>


Jenkins | Github Actions
-- | --
서버 설치가 필요하다. | 클라우드에서 동작하기 때문에 설치를 하지 않아도 된다.
작업이 동기적으로 일어나 배포하는데까지 비교적 많은 시간이 소요된다. | 비동기 CI/CD가 가능하여 배포하는데 소요되는 시간이 비교적 짧다.
계정과 트리거에 기반하고 있으며 Github 이벤트를 처리할 수 없다. | 모든 Github 이벤트에 대해 Github Actions를 제공하고 있으며 많은 언어와 프레임워크도 지원한다.
환경 호환성을 위하여 Docker 이미지에서 동작해야 한다. | 모든 환경에서 호환이 된다.
캐싱 기법을 위해 플러그인을 제공하고 있다. | 캐싱이 필요하다면 직접 캐싱 매커니즘을 작성해야 한다.
공유할 수 있는 기능을 제공하지 않는다. | Github 마켓 플레이스를 통해 공유가 가능하다.

---

<h1>결정</h1>
<p>Github Actions는 다음의 장점이 존재한다.</p>
<ul>
<li>설정의 간소화
<ul>
<li>Jenkins
<ul>
<li>설정에 많은 리소스가 투입된다.</li>
</ul>
</li>
<li>Github Actions
<ul>
<li>인프라 확장 및 운영 방법에 대한 신경을 덜 쓸 수 있다.</li>
</ul>
</li>
</ul>
</li>
<li>형상관리를 Github으로 진행할 경우 Github Actions를 사용할 수 있다.</li>
</ul>
<p>따라서 위와 같은 이유들로 인하여 규모가 크지 않은 이번 프로젝트에서는 Jenkins보다 Github Actions가 더 적합하다고 생각하여 결정하였다.</p>
