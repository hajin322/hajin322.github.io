---
layout: page
title: About
permalink: /
---

<section class="hero">

<div class="hero-top">
  <span class="hero-label">
    <span class="dot"></span>
    <span data-l="en" lang="en">Master's Student · SIAI Lab</span>
    <span data-l="ko" lang="ko">석사과정생 · 통계적 상호작용 AI 연구실</span>
  </span>
  <div class="lang-toggle" role="group" aria-label="Language / 언어">
    <button type="button" data-lang="en">EN</button>
    <button type="button" data-lang="ko" lang="ko">한국어</button>
  </div>
</div>

<div class="hero-grid">

<div class="hero-photo">
  <img src="{{ '/assets/images/hajin.jpg' | relative_url }}" alt="Sangjin Kim" loading="eager" fetchpriority="high">
</div>

<div class="hero-text">

<h1><span data-l="en" lang="en">Sangjin Kim</span><span data-l="ko" lang="ko">김상진</span></h1>

<h2 class="hero-role"><span class="italic">
  <span data-l="en" lang="en">bandit theory &amp; sequential decision-making</span>
  <span data-l="ko" lang="ko">밴딧 이론 &amp; 순차적 의사결정</span>
</span></h2>

<p class="hero-tagline" data-l="en" lang="en">
  I am a master's student at <strong><a class="person" href="https://www.siai.cau.ac.kr">SIAI Lab</a></strong>, Chung-Ang University (Seoul, Korea), advised by <strong><a class="person" href="https://scholar.google.com/citations?user=YRuPBq4AAAAJ&amp;hl=ko">Prof. Wonyoung Kim</a></strong>.
  I work on sequential decision-making under partial observability and robust estimation under bandit feedback,
  with a focus on best arm identification in linear bandits with partially observable features, where I design algorithms and prove what they can guarantee.
  This work is in progress: a workshop paper has been accepted at the NeurIPS 2026 MLxOR Workshop, and a patent application is in preparation.
</p>

<p class="hero-tagline" data-l="ko" lang="ko">
  중앙대학교(서울) <strong><a class="person" href="https://www.siai.cau.ac.kr">SIAI 연구실</a></strong>에서 <strong><a class="person" href="https://scholar.google.com/citations?user=YRuPBq4AAAAJ&amp;hl=ko">김원영 교수님</a></strong>의 지도를 받는 석사과정생입니다.
  부분 관측 환경에서의 순차적 의사결정과 밴딧 피드백 아래의 강건한 추정을 연구하며,
  특히 특징이 부분적으로만 관측되는 선형 밴딧에서의 최적 팔 식별(best arm identification)에 집중해 알고리즘을 설계하고 그 성능을 증명합니다.
  연구는 진행 중이며, 워크숍 논문이 NeurIPS 2026 MLxOR Workshop에 채택되었고 특허 출원을 준비하고 있습니다.
</p>

<p class="hero-tagline" data-l="en" lang="en">
  I plan to apply to PhD programs in the US in 2028.
  There, I want to carry these guarantees into broader machine learning, starting with my ongoing work on neural linear bandits and moving from bandits to machine learning frameworks that require efficient decisions under bandit feedback.
  Building on this research experience, I hope to tackle machine learning problems in which the features of the decision set are only partially observed, in particular how a representation can be learned from such features under bandit feedback.
</p>

<p class="hero-tagline" data-l="ko" lang="ko">
  2028년에 미국 박사과정에 지원할 계획입니다.
  박사과정에서는 이 보장을 더 넓은 기계학습으로 확장하고 싶습니다. 현재 진행 중인 neural linear bandit 연구에서 출발해, 밴딧을 넘어 밴딧 피드백 아래에서 효율적인 결정이 필요한 기계학습 프레임워크로 나아가려 합니다.
  이러한 연구 경험을 바탕으로, 의사결정 집합의 특징이 부분적으로만 관측되는 기계학습 문제, 특히 그런 특징으로부터 밴딧 피드백 아래에서 표현을 어떻게 학습할 수 있는지를 다루고 싶습니다.
</p>

<div class="hero-links">
  <a href="mailto:{{ site.author.email }}"><span>Email</span></a>
  <a href="https://github.com/{{ site.author.github }}">GitHub</a>
  <a href="https://www.linkedin.com/in/hajin322/">LinkedIn</a>
  <a href="{{ site.author.orcid }}">ORCID</a>
  <a href="{{ '/pages/' | relative_url }}">Pages</a>
</div>

</div>
</div>
</section>

<section class="section" id="publications">
  <h2 class="section-title">
    <span class="num">01</span>
    <span><span data-l="en" lang="en">Publications and patent</span><span data-l="ko" lang="ko">논문 및 특허</span></span>
    <span class="line"></span>
  </h2>
  <p class="cv-lead"><span data-l="en" lang="en">Workshop Papers</span><span data-l="ko" lang="ko">워크샵 논문</span></p>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name">Best Arm Identification in Linear Bandits with Partially Observable Features</span>
        <span class="cv-when"><span data-l="en" lang="en">2026</span><span data-l="ko" lang="ko">2026년</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        <strong>Sangjin Kim</strong>, Wonyoung Kim&#42;<br>
        Second Workshop on MLxOR, NeurIPS 2026
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        <strong>김상진</strong>, 김원영&#42;<br>
        NeurIPS 2026 제2회 MLxOR 워크샵
      </p>
    </div>
  </div>
  <p class="cv-lead"><span data-l="en" lang="en">Patent</span><span data-l="ko" lang="ko">특허</span></p>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name">Method for Selecting Candidate Alternative and Apparatus Thereof</span>
        <span class="cv-when"><span data-l="en" lang="en">In preparation</span><span data-l="ko" lang="ko">준비 중</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        <strong>Sangjin Kim</strong>, Wonyoung Kim&#42;<br>
        Korean Patent Application
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        <strong>김상진</strong>, 김원영&#42;<br>
        국내 특허 출원
      </p>
    </div>
  </div>
  <p class="cv-note"><span data-l="en" lang="en">&#42;: Advisor</span><span data-l="ko" lang="ko">&#42;: 지도교수</span></p>
</section>

<section class="section" id="research">
  <h2 class="section-title">
    <span class="num">02</span>
    <span><span data-l="en" lang="en">Research experience</span><span data-l="ko" lang="ko">연구 경력</span></span>
    <span class="line"></span>
  </h2>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name"><span data-l="en" lang="en">SIAI Lab, Student Researcher</span><span data-l="ko" lang="ko">SIAI 연구실, 학생 연구원</span></span>
        <span class="cv-when"><span data-l="en" lang="en">Sep. 2025 – Present</span><span data-l="ko" lang="ko">2025년 9월 – 현재</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        <strong>Advisor:</strong> Dr. Wonyoung Kim
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        <strong>지도교수:</strong> 김원영 교수
      </p>
      <p class="cv-body" data-l="en" lang="en">
        <strong>Best Arm Identification in Linear Bandits with Partially Observable Features</strong>
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        <strong>부분 관측 특징을 가진 선형 밴딧에서의 최적 팔 식별</strong>
      </p>
      <ul class="cv-bullets" data-l="en" lang="en">
        <li>Formulated best arm identification in linear bandits where only a subset of features is observable, while the unobserved features can shift the corresponding rewards.</li>
        <li>Developed Orthogonal Augmentation (OA), which decomposes the rewards into a component in the column space of the observable feature matrix and a component in its orthogonal complement.</li>
        <li>Proposed the CoLF algorithm, which allocates samples via a mixed G-optimal design, augments features through OA, and imputes missing rewards under bandit feedback using a doubly robust (DR) estimator.</li>
      </ul>
      <ul class="cv-bullets" data-l="ko" lang="ko">
        <li>특징의 일부만 관측되고, 관측되지 않은 특징이 보상을 바꿀 수 있는 선형 밴딧에서 최적 팔 식별 문제를 정식화했습니다.</li>
        <li>보상을 관측 특징 행렬의 열공간 성분과 그 직교 여공간 성분으로 분해하는 Orthogonal Augmentation(OA)을 개발했습니다.</li>
        <li>혼합 G-최적 설계로 표본을 배분하고, OA로 특징을 보강하며, 밴딧 피드백 아래 누락된 보상을 이중 강건(DR) 추정량으로 대체하는 CoLF 알고리즘을 제안했습니다.</li>
      </ul>
      <p class="cv-body" data-l="en" lang="en">
        <strong>Neural Linear Bandits</strong> (ongoing)
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        <strong>Neural Linear Bandits</strong> (진행 중)
      </p>
    </div>
  </div>
  <p class="cv-lead"><span data-l="en" lang="en">Funded research projects</span><span data-l="ko" lang="ko">연구 과제</span></p>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name">Decision Making Agent Learning Partially Observable Covariate with Maximally Explainable Basis Augmentation</span>
        <span class="cv-when"><span data-l="en" lang="en">Mar. 2026 – Feb. 2027</span><span data-l="ko" lang="ko">2026년 3월 – 2027년 2월</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Research Assistant · Ministry of Science and ICT (MSIT), Korea · PI: Dr. Wonyoung Kim
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        연구 보조원 · 과학기술정보통신부 · 연구책임자: 김원영 교수
      </p>
    </div>

    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name">Sequential Decision Making Algorithm with Partially Observable Features</span>
        <span class="cv-when"><span data-l="en" lang="en">Sep. 2025 – Aug. 2026</span><span data-l="ko" lang="ko">2025년 9월 – 2026년 8월</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Research Assistant · Ministry of Science and ICT (MSIT), Korea · PI: Dr. Wonyoung Kim
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        연구 보조원 · 과학기술정보통신부 · 연구책임자: 김원영 교수
      </p>
    </div>
  </div>

</section>

<section class="section" id="projects">
  <h2 class="section-title">
    <span class="num">03</span>
    <span><span data-l="en" lang="en">Projects</span><span data-l="ko" lang="ko">프로젝트</span></span>
    <span class="line"></span>
  </h2>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name">Prompt Unexplained on CLIP Zero-Shot Classification</span>
        <span class="cv-when"><span data-l="en" lang="en">Sep. 2026 – Present</span><span data-l="ko" lang="ko">2026년 9월 – 현재</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        <em>CUAI (Chung-Ang University AI Society), Data Analysis Track · Team project</em>
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        <em>CUAI (중앙대학교 AI 학회), 데이터 분석 트랙 · 팀 프로젝트</em>
      </p>
      <ul class="cv-bullets" data-l="en" lang="en">
        <li>Investigated why CLIP zero-shot accuracy varies by more than 10 percentage points across prompt templates, using 80 templates, 1,000 ImageNet classes, and three CLIP encoders (ViT-B/32, ViT-L/14, RN50).</li>
        <li>Decomposed the template-by-class accuracy matrix into its orthogonal projection onto the span of PCA-based text-embedding features and a residual, with split-half noise correction and held-out validation.</li>
        <li>Found that 48–65% of the noise-corrected variation remains unexplained, spread across all 71 residual directions, so prompt quality must be assessed by sampling rather than predicted from embeddings.</li>
        <li>Preparing the paper for submission to the CUAI Winter Conference.</li>
      </ul>
      <ul class="cv-bullets" data-l="ko" lang="ko">
        <li>프롬프트 템플릿에 따라 CLIP 제로샷 정확도가 10%p 넘게 달라지는 이유를, 템플릿 80개, ImageNet 클래스 1,000개, CLIP 인코더 세 종류(ViT-B/32, ViT-L/14, RN50)로 분석했습니다.</li>
        <li>템플릿×클래스 정확도 행렬을 PCA 기반 텍스트 임베딩 특징의 생성 공간으로의 직교 사영과 잔차로 분해하고, split-half 잡음 보정과 held-out 검증을 적용했습니다.</li>
        <li>잡음을 보정한 변동의 48–65%가 71개 잔차 방향 전체에 퍼진 채 설명되지 않아, 프롬프트 품질은 임베딩으로 예측하기보다 샘플링으로 평가해야 함을 보였습니다.</li>
        <li>CUAI 겨울 학술대회 투고를 위한 논문을 준비하고 있습니다.</li>
      </ul>
    </div>
  </div>

</section>

<section class="section" id="education">
  <h2 class="section-title">
    <span class="num">04</span>
    <span><span data-l="en" lang="en">Education</span><span data-l="ko" lang="ko">학력</span></span>
    <span class="line"></span>
  </h2>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name"><span data-l="en" lang="en">Chung-Ang University</span><span data-l="ko" lang="ko">중앙대학교</span></span>
        <span class="cv-when"><span data-l="en" lang="en">Sep. 2026 – Feb. 2028 (expected)</span><span data-l="ko" lang="ko">2026년 9월 – 2028년 2월 (예정)</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Master of Science in Artificial Intelligence
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        AI학과 석사
      </p>
    </div>

    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name"><span data-l="en" lang="en">Chung-Ang University</span><span data-l="ko" lang="ko">중앙대학교</span></span>
        <span class="cv-when"><span data-l="en" lang="en">Mar. 2021 – Aug. 2026</span><span data-l="ko" lang="ko">2021년 3월 – 2026년 8월</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Bachelor of Science in Artificial Intelligence<br>
        <strong>Magna Cum Laude</strong>, GPA 3.65/4.0
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        AI학과 학사<br>
        <strong>우등 졸업</strong> (Magna Cum Laude), 평점 3.65/4.0
      </p>
    </div>
  </div>

</section>

<section class="section" id="teaching">
  <h2 class="section-title">
    <span class="num">05</span>
    <span><span data-l="en" lang="en">Teaching experience</span><span data-l="ko" lang="ko">강의 경력</span></span>
    <span class="line"></span>
  </h2>
  <p class="cv-lead"><span data-l="en" lang="en">Teaching Assistant, Chung-Ang University</span><span data-l="ko" lang="ko">조교 (TA), 중앙대학교</span></p>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name"><span data-l="en" lang="en">Reinforcement Learning</span><span data-l="ko" lang="ko">강화학습</span></span>
        <span class="cv-when"><span data-l="en" lang="en">Fall 2026</span><span data-l="ko" lang="ko">2026년 2학기</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Supported a class of 22 students on multi-armed bandit theory, exercises and assignments.
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        22명 수강생의 다중 슬롯 밴딧 이론 이해와 실습, 과제를 지원했습니다.
      </p>
    </div>

    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name"><span data-l="en" lang="en">Artificial Intelligence Project 2</span><span data-l="ko" lang="ko">인공지능 프로젝트 2</span></span>
        <span class="cv-when"><span data-l="en" lang="en">Fall 2026</span><span data-l="ko" lang="ko">2026년 2학기</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Supported a class of 15 students with computing resources and assignments.
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        15명 수강생의 컴퓨팅 자원 사용과 과제를 지원했습니다.
      </p>
    </div>

    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name"><span data-l="en" lang="en">Data &amp; AI Literacy</span><span data-l="ko" lang="ko">데이터와 AI 리터러시</span></span>
        <span class="cv-when"><span data-l="en" lang="en">Winter 2026</span><span data-l="ko" lang="ko">2026년 겨울학기</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        One of two TAs for a cohort of 1,286 incoming students.
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        신입생 1,286명을 맡은 두 명의 조교 중 한 명이었습니다.
      </p>
    </div>
  </div>

</section>

<section class="section" id="service">
  <h2 class="section-title">
    <span class="num">06</span>
    <span><span data-l="en" lang="en">Service and activities</span><span data-l="ko" lang="ko">학술 활동</span></span>
    <span class="line"></span>
  </h2>
  <p class="cv-lead"><span data-l="en" lang="en">Academic service</span><span data-l="ko" lang="ko">학술 봉사</span></p>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name">Peer Review Assistant, NeurIPS 2026 MLxOR Workshop</span>
        <span class="cv-when"><span data-l="en" lang="en">2026</span><span data-l="ko" lang="ko">2026년</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Reviewed one paper under faculty supervision.
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        지도교수의 감독 아래 논문 한 편을 리뷰했습니다.
      </p>
    </div>
  </div>
  <p class="cv-lead"><span data-l="en" lang="en">Student organizations</span><span data-l="ko" lang="ko">학생 단체</span></p>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name"><span data-l="en" lang="en">CUAI, Chung-Ang University AI Society · Member</span><span data-l="ko" lang="ko">CUAI, 중앙대학교 AI 학회 · 회원</span></span>
        <span class="cv-when"><span data-l="en" lang="en">Sep. 2026 – Present</span><span data-l="ko" lang="ko">2026년 9월 – 현재</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Data Analysis Track; selected as one of about 40 members.
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        데이터 분석 트랙. 약 40명의 회원 중 한 명으로 선발되었습니다.
      </p>
    </div>

    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name"><span data-l="en" lang="en">CAIAS, Statistical Learning Theory Study Group · Leader</span><span data-l="ko" lang="ko">CAIAS, 통계적 학습 이론 스터디 · 리더</span></span>
        <span class="cv-when"><span data-l="en" lang="en">Jan. 2026 – Aug. 2026</span><span data-l="ko" lang="ko">2026년 1월 – 8월</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Led a department-certified study group on <em>Understanding Machine Learning</em> (Shalev-Shwartz and Ben-David, 2014), extended to optimization, geometry, representation and generalization.
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        <em>Understanding Machine Learning</em> (Shalev-Shwartz and Ben-David, 2014)을 바탕으로 한 학과 공인 스터디를 이끌고, 최적화·기하·표현·일반화 관점으로 확장했습니다.
      </p>
    </div>

    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name"><span data-l="en" lang="en">CAS, Convex Optimization Study Group · Founder &amp; Vice President</span><span data-l="ko" lang="ko">CAS, 볼록최적화 스터디 · 창립자 겸 부회장</span></span>
        <span class="cv-when"><span data-l="en" lang="en">Mar. 2025 – Dec. 2025</span><span data-l="ko" lang="ko">2025년 3월 – 12월</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en">
        Founded and co-led a department-certified study group on Boyd and Vandenberghe's <em>Convex Optimization</em>.
      </p>
      <p class="cv-body" data-l="ko" lang="ko">
        Boyd와 Vandenberghe의 <em>Convex Optimization</em>을 다루는 학과 공인 스터디를 창립하고 함께 이끌었습니다.
      </p>
    </div>
  </div>

</section>

<section class="section" id="awards">
  <h2 class="section-title">
    <span class="num">07</span>
    <span><span data-l="en" lang="en">Awards</span><span data-l="ko" lang="ko">장학 및 수상</span></span>
    <span class="line"></span>
  </h2>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-top">
        <span class="cv-name">
          <span data-l="en" lang="en">
          <a href="https://photo.cau.ac.kr/cms/FR_CON/BoardView.do?SITE_NO=6&amp;MENU_ID=20&amp;CONTENTS_NO=1&amp;P_TAB_NO=1&amp;BOARD_SEQ=2&amp;BBS_SEQ=3477">NKL Law Steve Jaeyoun Kim Scholarship</a>
          <span class="cv-amount">($1,500)</span>
          </span>
          <span data-l="ko" lang="ko">
          <a href="https://photo.cau.ac.kr/cms/FR_CON/BoardView.do?SITE_NO=6&amp;MENU_ID=20&amp;CONTENTS_NO=1&amp;P_TAB_NO=1&amp;BOARD_SEQ=2&amp;BBS_SEQ=3477">NKL Law 김재연 장학금</a>
          <span class="cv-amount">(₩2,000,000)</span>
          </span>
        </span>
        <span class="cv-when"><span data-l="en" lang="en">Apr. 2026</span><span data-l="ko" lang="ko">2026년 4월</span></span>
      </div>
      <p class="cv-body" data-l="en" lang="en"><em>Chung-Ang University — one of five engineering undergraduates selected for academic excellence</em></p>
      <p class="cv-body" data-l="ko" lang="ko"><em>중앙대학교 — 학업 우수로 선발된 공과대학 학부생 5명 중 한 명</em></p>
    </div>
  </div>
</section>

<section class="section" id="skills">
  <h2 class="section-title">
    <span class="num">08</span>
    <span><span data-l="en" lang="en">Skills</span><span data-l="ko" lang="ko">기술 및 언어</span></span>
    <span class="line"></span>
  </h2>
  <p class="cv-plain" data-l="en" lang="en"><strong>Languages:</strong> Korean (native), English</p>
  <p class="cv-plain" data-l="ko" lang="ko"><strong>언어:</strong> 한국어 (모국어), 영어</p>
  <p class="cv-plain" data-l="en" lang="en"><strong>Programming:</strong> C, Java, Python, LaTeX, Linux</p>
  <p class="cv-plain" data-l="ko" lang="ko"><strong>프로그래밍:</strong> C, Java, Python, LaTeX, Linux</p>
</section>
