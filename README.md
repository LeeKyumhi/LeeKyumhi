<img src="./assets/banner.svg" width="100%" alt="Kyumhi Lee, back-end developer. Stack: Java, Spring Boot, JPA. Database: PostgreSQL, MongoDB. Speaks Korean, Chinese and English.">

## About me

```java
record Developer(String name, String role, String studied, List<String> speaks) {}

var me = new Developer(
    "Kyumhi Lee",
    "Back-end developer",
    "Business Administration, Sungkyunkwan University",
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
        <img alt="Spring Security" src="https://img.shields.io/badge/Spring%20Security-14304A?style=flat-square&logo=springsecurity&logoColor=white">
        <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-14304A?style=flat-square&logo=postgresql&logoColor=white">
        <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-14304A?style=flat-square&logo=mongodb&logoColor=white">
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
        <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-14304A?style=flat-square&logo=springboot&logoColor=white">
        <img alt="JPA" src="https://img.shields.io/badge/JPA-14304A?style=flat-square&logo=hibernate&logoColor=white">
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
        <img alt="React" src="https://img.shields.io/badge/React-14304A?style=flat-square&logo=react&logoColor=white">
        <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-14304A?style=flat-square&logo=typescript&logoColor=white">
        <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-14304A?style=flat-square&logo=fastapi&logoColor=white">
      </p>
    </td>
  </tr>
</table>

## Tech

| | |
|---|---|
| **Back-end** | <img alt="Java" src="https://img.shields.io/badge/Java-14304A?style=flat-square&logo=openjdk&logoColor=white"> <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-14304A?style=flat-square&logo=springboot&logoColor=white"> <img alt="Spring Security" src="https://img.shields.io/badge/Spring%20Security-14304A?style=flat-square&logo=springsecurity&logoColor=white"> <img alt="JPA" src="https://img.shields.io/badge/JPA-14304A?style=flat-square&logo=hibernate&logoColor=white"> |
| **Database** | <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-14304A?style=flat-square&logo=postgresql&logoColor=white"> <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-14304A?style=flat-square&logo=mongodb&logoColor=white"> <img alt="Supabase" src="https://img.shields.io/badge/Supabase-14304A?style=flat-square&logo=supabase&logoColor=white"> |
| **Front-end** | <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-14304A?style=flat-square&logo=typescript&logoColor=white"> <img alt="React" src="https://img.shields.io/badge/React-14304A?style=flat-square&logo=react&logoColor=white"> |
| **Tools** | <img alt="Docker" src="https://img.shields.io/badge/Docker-14304A?style=flat-square&logo=docker&logoColor=white"> <img alt="Git" src="https://img.shields.io/badge/Git-14304A?style=flat-square&logo=git&logoColor=white"> |
