---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
.news-card {
  border: 1px solid var(--global-border-color);
  border-radius: 8px;
  padding: 14px 16px 6px;
  margin: 0 0 1.5em;
  font-size: 0.82em;
  background: rgba(128, 128, 128, 0.12);
  color: inherit;
}
.news-card h2 {
  margin: 0 0 10px; padding: 0; border: 0;
  font-size: 1.1em; letter-spacing: 0.04em;
}
.news-scroll {
  max-height: 300px; overflow-y: auto; padding-right: 6px;
  -webkit-mask-image: linear-gradient(to bottom, #000 85%, transparent);
          mask-image: linear-gradient(to bottom, #000 85%, transparent);
}
.news-scroll { scrollbar-width: thin; scrollbar-color: rgba(128,128,128,0.5) transparent; }
.news-scroll::-webkit-scrollbar { width: 6px; }
.news-scroll::-webkit-scrollbar-thumb { background: rgba(128,128,128,0.5); border-radius: 3px; }
.news-list { list-style: none; margin: 0; padding: 2px 0 18px 6px; }
.news-list li {
  position: relative; margin: 0; padding: 0 0 14px 18px;
  border-left: 2px solid var(--global-border-color);
}
.news-list li:last-child { border-left-color: transparent; }
.news-list li::before {
  content: ""; position: absolute; left: -6px; top: 3px;
  width: 10px; height: 10px; border-radius: 50%;
  background: var(--global-link-color);
}
.news-date {
  display: block; font-weight: 700; font-size: 0.85em;
  text-transform: uppercase; letter-spacing: 0.06em;
  color: var(--global-link-color); line-height: 1.2; margin-bottom: 2px;
}
@media (min-width: 1024px) {
  .news-card { float: right; width: 300px; margin: 4px 0 1em 1.5em; }
  .news-scroll { max-height: 360px; }
}
</style>

<div class="news-card">
<h2>News</h2>
<div class="news-scroll">
<ul class="news-list">
<li><span class="news-date">Dec 2026</span>I will TA ME 3460: Robot Dynamics and Control (undergraduate) in Spring 2027.</li>
<li><span class="news-date">Dec 2026</span>Released code for my papers: <a href="https://github.com/Multi-Agent-Robotics-and-Autonomy-Lab/rspect">RSPECT</a>, <a href="https://github.com/Multi-Agent-Robotics-and-Autonomy-Lab/precedence-aware-uav-ugv-planning">precedence-aware planning</a>, and a <a href="https://github.com/cahiter/multi-uav-ugv-planning">Crazyflie + TurtleBot 4 hardware stack</a>.</li>
<li><span class="news-date">Oct 2026</span><a href="https://arxiv.org/abs/2610.12670">Precedence-constrained UAV–UGV planning</a> submitted to ACC 2027.</li>
<li><span class="news-date">Sep 2026</span>Two papers at IROS 2026 in Pittsburgh: <a href="https://ieeexplore.ieee.org/document/11776557">PRO-SPECT</a> and <a href="https://ieeexplore.ieee.org/document/11777211">energy-aware collaborative exploration</a>.</li>
<li><span class="news-date">Jun 2026</span><a href="https://doi.org/10.1007/s10846-026-02426-5">RSPECT</a> published in the Journal of Intelligent &amp; Robotic Systems. Watch the <a href="https://youtu.be/jQkGfwVTdBc">two-team hardware experiment</a>.</li>
</ul>
</div>
</div>

Ph.D. candidate at Northeastern University, advised by Prof. Yasin Yazıcıoğlu in the Multi-Agent Robotics and Autonomy Laboratory (MuRAL), working on planning and coordination for heterogeneous, energy-constrained multi-robot teams.

I focus on teams of drones (UAVs) that ride on and recharge from ground robots (UGVs). I formulate long-horizon missions such as aerial monitoring, ordered inspection, and collaborative exploration as mixed-integer programs, and design scalable algorithms with provable guarantees: feasibility, worst-case complexity, robustness to disturbances, and probabilistic safety under online replanning. I validate them in simulation and in hardware experiments.

<div style="clear: both;"></div>

## Research interests

- Multi-robot planning and control
- Energy-aware autonomy
- Exploration and coverage
- Planning under uncertainty
- Vehicle routing and combinatorial optimization

## Education

- **Ph.D. in Mechanical Engineering** <br>
  Northeastern University, Boston, MA (expected May 2028) — Concentration: Mechatronics
- **M.Sc. in Robotics** <br>
  Northeastern University, Boston, MA (April 2026) — Concentration: Electrical and Computer Engineering
- **B.Sc. in Mechanical Engineering** <br>
  Bilkent University, Ankara, Turkey (June 2023)
