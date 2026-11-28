
---
layout: single
title: ""
author_profile: false
classes: wide
---

<style>
.academic-home {
  max-width: 1100px;
  margin: 0 auto;
  color: #344054;
}

.academic-hero {
  display: flex;
  align-items: center;
  gap: 55px;
  padding: 55px 45px;
  margin: 10px 0 55px;
  background: #f5f8fc;
  border-radius: 12px;
  border: 1px solid #e8edf4;
}

.academic-hero-content {
  flex: 1;
}

.academic-hero h1 {
  margin: 0 0 14px;
  color: #17365d;
  font-size: 2.25em;
  line-height: 1.25;
  letter-spacing: -0.7px;
}

.academic-subtitle {
  color: #3973a8;
  font-size: 1.15em;
  font-weight: 600;
  margin-bottom: 22px;
}

.academic-description {
  font-size: 1.02em;
  line-height: 1.9;
  color: #526174;
  margin-bottom: 0;
}

.academic-portrait {
  flex: 0 0 230px;
  text-align: center;
}

.academic-portrait img {
  width: 210px;
  height: 210px;
  object-fit: cover;
  object-position: center top;
  border-radius: 50%;
  border: 5px solid #ffffff;
  box-shadow: 0 5px 22px rgba(30, 55, 90, 0.12);
}

.academic-section {
  margin: 0 0 50px;
}

.academic-section h2 {
  color: #17365d;
  font-size: 1.65em;
  border-bottom: 2px solid #dce6f1;
  padding-bottom: 13px;
  margin-bottom: 25px;
}

.research-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.research-card {
  padding: 22px 24px;
  background: #ffffff;
  border: 1px solid #e5eaf0;
  border-radius: 9px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.research-card:hover {
  border-color: #9bb9d8;
  box-shadow: 0 5px 18px rgba(30, 55, 90, 0.07);
}

.research-card h3 {
  color: #244f7a;
  font-size: 1.08em;
  margin: 0 0 10px;
}

.research-card p {
  color: #64748b;
  font-size: 0.94em;
  line-height: 1.8;
  margin: 0;
}

@media screen and (max-width: 767px) {
  .academic-hero {
    flex-direction: column-reverse;
    text-align: center;
    padding: 32px 22px;
    gap: 25px;
  }

  .academic-hero h1 {
    font-size: 1.8em;
  }

  .academic-portrait {
    flex-basis: auto;
  }

  .academic-portrait img {
    width: 175px;
    height: 175px;
  }

  .research-grid {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="academic-home">

  <section class="academic-hero">

    <div class="academic-hero-content">
      <h1>Dr. Behzad Hassannezhad Kashani</h1>

      <div class="academic-subtitle">
        Researcher in Media Management and Communication Studies
      </div>

      <p class="academic-description">
        Dr. Behzad Hassannezhad Kashani is a researcher in Media Management
        with research interests in media policy, cyberspace policymaking,
        communication studies, marketing communication, and strategic media planning.
      </p>
    </div>

    <div class="academic-portrait">
      <img src="/assets/images/profile.jpg"
           alt="Dr. Behzad Hassannezhad Kashani">
    </div>

  </section>

  <section class="academic-section">

    <h2>Research Interests</h2>

    <div class="research-grid">

      <div class="research-card">
        <h3>Media Management</h3>
        <p>
          Research on media organizations, media systems, and management
          approaches in the field of communication.
        </p>
      </div>

      <div class="research-card">
        <h3>Media Policy and Cyberspace Policymaking</h3>
        <p>
          Research on internet management, cyberspace policymaking processes,
          and policy-related issues in digital environments.
        </p>
      </div>

      <div class="research-card">
        <h3>Communication Studies</h3>
        <p>
          Research interests include human communication, communication
          technologies, and media-related social and organizational issues.
        </p>
      </div>

      <div class="research-card">
        <h3>Marketing Communication</h3>
        <p>
          Research on advertising planning, strategic media planning,
          and communication strategies.
        </p>
      </div>

      <div class="research-card">
        <h3>Management Studies</h3>
        <p>
          Research activities related to management concepts
          and organizational issues.
        </p>
      </div>

    </div>

  </section>

</div>
