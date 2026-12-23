<img src="./assets/banner.svg" width="100%" alt="Kyumhi Lee, back-end developer. Stack: Java, Spring Boot, JPA. Database: PostgreSQL, MongoDB.">

## About me

```java
record Developer(String name, String role, String studied, List<String> speaks) {}

var me = new Developer(
    "Kyumhi Lee",
    "Back-end developer",
    "Business Administration and Software Engineer, Sungkyunkwan University",
    List.of("한국어", "中文 (HSK 6)", "English")
);
```

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📰 <a href="https://github.com/LeeKyumhi/sb15-monew-team02">MoNew</a></h3>
      <p>News service that collects articles by interest. Back-end team of 5, Nov to Dec 2026.</p>
      <ul>
        <li><b>JWT login</b> with refresh token rotation. If a used token comes back, all refresh tokens of that user are revoked.</li>
        <li><b>Closed a login timing leak</b> that revealed which emails had accounts. The median gap went from 112.3 ms to 0.1 ms.</li>
        <li><b>User activity API</b> that combines PostgreSQL and MongoDB data.</li>
      </ul>
      <p>
        <img alt="Spring Security" src="https://img.shields.io/badge/Spring%20Security-161B22?style=flat-square&logo=springsecurity&logoColor=6DB33F">
        <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql&logoColor=699ECA">
        <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-161B22?style=flat-square&logo=mongodb&logoColor=47A248">
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🏢 <a href="https://github.com/LeeKyumhi/b-15---HR-Banck--team-3-">HR Bank</a></h3>
      <p>HR management system for employees and departments. Back-end team of 4, Oct 2026.</p>
      <ul>
        <li><b>Department and employee APIs</b>: create, read, update and delete.</li>
        <li><b>Department list</b> with search, sorting and cursor pagination.</li>
        <li><b>Employee numbers</b> generated from the hire year and a sequence.</li>
      </ul>
      <p>
        <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-161B22?style=flat-square&logo=springboot&logoColor=6DB33F">
        <img alt="JPA" src="https://img.shields.io/badge/JPA-161B22?style=flat-square&logo=hibernate&logoColor=BCAE79">
      </p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>🎼 <a href="https://github.com/LeeKyumhi/guitar-scale-practice">Fretline</a></h3>
      <p>Web app that analyses a song and shows its chords on a guitar fretboard in time with the music. Personal project.</p>
      <ul>
        <li><b>Analysis server</b> in Python (FastAPI) that finds chords, key and tempo in a song, using the open BTC and beat_this models.</li>
        <li><b>1,040 automated tests</b> with Vitest.</li>
      </ul>
      <p>
        <img alt="React" src="https://img.shields.io/badge/React-161B22?style=flat-square&logo=react&logoColor=61DAFB">
        <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=3178C6">
        <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-161B22?style=flat-square&logo=fastapi&logoColor=009688">
      </p>
    </td>
  </tr>
</table>

## Tech

<table>
  <tr>
    <td align="right"><b>Back-end</b></td>
    <td>
      <img alt="Java" src="https://img.shields.io/badge/Java-161B22?style=flat-square&logo=openjdk&logoColor=ED8B00">
      <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-161B22?style=flat-square&logo=springboot&logoColor=6DB33F">
      <img alt="Spring Security" src="https://img.shields.io/badge/Spring%20Security-161B22?style=flat-square&logo=springsecurity&logoColor=6DB33F">
      <img alt="JPA" src="https://img.shields.io/badge/JPA-161B22?style=flat-square&logo=hibernate&logoColor=BCAE79">
      <img alt="Flask" src="https://img.shields.io/badge/Flask-161B22?style=flat-square&logo=flask&logoColor=white">
    </td>
  </tr>
  <tr>
    <td align="right"><b>Database</b></td>
    <td>
      <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql&logoColor=699ECA">
      <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-161B22?style=flat-square&logo=mongodb&logoColor=47A248">
      <img alt="Supabase" src="https://img.shields.io/badge/Supabase-161B22?style=flat-square&logo=supabase&logoColor=3FCF8E">
    </td>
  </tr>
  <tr>
    <td align="right"><b>AI &amp; Data</b></td>
    <td>
      <img alt="RAG Systems" src="https://img.shields.io/badge/RAG%20Systems-3B82F6?style=flat-square">
      <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-161B22?style=flat-square&logo=pytorch&logoColor=EE4C2C">
      <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-161B22?style=flat-square&logo=tensorflow&logoColor=FF6F00">
    </td>
  </tr>
  <tr>
    <td align="right"><b>Front-end</b></td>
    <td>
      <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=3178C6">
      <img alt="React" src="https://img.shields.io/badge/React-161B22?style=flat-square&logo=react&logoColor=61DAFB">
    </td>
  </tr>
  <tr>
    <td align="right"><b>Infra &amp; Tools</b></td>
    <td>
      <img alt="AWS" src="https://img.shields.io/badge/AWS-161B22?style=flat-square">
      <img alt="Docker" src="https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=2496ED">
      <img alt="Git" src="https://img.shields.io/badge/Git-161B22?style=flat-square&logo=git&logoColor=F05032">
    </td>
  </tr>
</table>
