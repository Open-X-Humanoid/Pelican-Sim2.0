# Pelican-Sim2.0

Code for paper: Pelican-Sim 2.0

## 🏆 Pelican-Sim 2.0 ranks #1 on 9 leaderboards

<table>
  <thead>
    <tr>
      <th align="left">Benchmark</th>
      <th align="left">Track or category</th>
      <th>Rank</th>
      <th align="right">Score</th>
      <th align="right">Runner-up</th>
      <th align="right">Lead</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3"><a href="https://worldoracle-benchmark.github.io/leaderboard.html"><strong>WorldOracle</strong></a><br><strong>AgiBot G2</strong> · SV</td>
      <td>Core</td>
      <td align="center"><strong>🥇&nbsp;1/12</strong></td>
      <td align="right"><strong>78.73</strong></td>
      <td align="right">GE-Sim 2.0 · 73.20</td>
      <td align="right">+5.53</td>
    </tr>
    <tr>
      <td>Policy</td>
      <td align="center"><strong>🥇&nbsp;1/12</strong></td>
      <td align="right"><strong>73.14</strong></td>
      <td align="right">GE-Sim 2.0 · 62.61</td>
      <td align="right">+10.53</td>
    </tr>
    <tr>
      <td>Long</td>
      <td align="center"><strong>🥇&nbsp;1/12</strong></td>
      <td align="right"><strong>69.74</strong></td>
      <td align="right">GE-Sim 2.0 · 62.57</td>
      <td align="right">+7.17</td>
    </tr>
    <tr>
      <td rowspan="2"><a href="https://worldoracle-benchmark.github.io/leaderboard.html"><strong>WorldOracle</strong></a><br><strong>YAM</strong> · SV</td>
      <td>Core</td>
      <td align="center"><strong>🥇&nbsp;1/12</strong></td>
      <td align="right"><strong>78.45</strong></td>
      <td align="right">HWM-AC · 69.21</td>
      <td align="right">+9.24</td>
    </tr>
    <tr>
      <td>Long</td>
      <td align="center"><strong>🥇&nbsp;1/12</strong></td>
      <td align="right"><strong>63.74</strong></td>
      <td align="right">BWM · 54.73</td>
      <td align="right">+9.01</td>
    </tr>
    <tr>
      <td rowspan="2"><a href="https://evophys.com/WorldSimProbe/#results"><strong>WorldSimProbe</strong></a><br>RoboTwin · RMFA</td>
      <td>T2 · Control Coverage</td>
      <td align="center"><strong>🥇&nbsp;1/10</strong></td>
      <td align="right"><strong>79.3</strong></td>
      <td align="right">Delta · 64.5</td>
      <td align="right">+14.8</td>
    </tr>
    <tr>
      <td>T3 · Source Behavior</td>
      <td align="center"><strong>🥇&nbsp;1/10</strong></td>
      <td align="right"><strong>76.7</strong></td>
      <td align="right">Delta · 74.1</td>
      <td align="right">+2.6</td>
    </tr>
    <tr>
      <td rowspan="2"><a href="https://www.triworldbench.com/#leaderboard"><strong>TriWorldBench</strong></a><br>Category scores</td>
      <td>Tri-View Consistency</td>
      <td align="center"><strong>🥇&nbsp;1/79</strong></td>
      <td align="right"><strong>87.68</strong></td>
      <td align="right">BWM-Pro · 85.73</td>
      <td align="right">+1.95</td>
    </tr>
    <tr>
      <td>Task Alignment</td>
      <td align="center"><strong>🥇&nbsp;1/79</strong></td>
      <td align="right"><strong>87.65</strong></td>
      <td align="right">BWM-Pro · 87.48</td>
      <td align="right">+0.17</td>
    </tr>
  </tbody>
</table>

<sub>Results as of December 14, 2026. WorldOracle ranks certified models by single-view (SV) score.</sub>

## News

- **2026-12-14** — 🏆 **Pelican-Sim 2.0** ranks **#1** on all five [WorldOracle](https://worldoracle-benchmark.github.io/leaderboard.html) leaderboards for **AgiBot G2** and **YAM**.
  It earned the highest **single-view score** among 12 certified models in each evaluation.

  | Platform | [Core](https://worldoracle-benchmark.github.io/leaderboard.html#leaderboard) | [Policy](https://worldoracle-benchmark.github.io/leaderboard.html#policy-track) | [Long](https://worldoracle-benchmark.github.io/leaderboard.html#long-horizon) |
  | :--- | ---: | ---: | ---: |
  | **AgiBot G2** | **78.73** | **73.14** | **69.74** |
  | **YAM** | **78.45** | — | **63.74** |

  WorldOracle evaluates policy rollouts on AgiBot G2 only.

  <details>
    <summary><strong>AgiBot G2</strong> · Certified leaderboards for Core, Policy and Long</summary>
    <p><strong>WorldOracle-Core · Short-horizon prediction</strong></p>
    <img src="assets/worldoracle_core_agibot_g2.png" width="100%" alt="WorldOracle-Core on AgiBot G2, sorted by single-view score. Pelican-Sim 2.0 leads with 78.73.">
    <p><strong>WorldOracle-Policy · Policy rollouts</strong></p>
    <img src="assets/worldoracle_policy_agibot_g2.png" width="100%" alt="WorldOracle-Policy on AgiBot G2, sorted by single-view score. Pelican-Sim 2.0 leads with 73.14.">
    <p><strong>WorldOracle-Long · Complete episodes</strong></p>
    <img src="assets/worldoracle_long_agibot_g2.png" width="100%" alt="WorldOracle-Long on AgiBot G2, sorted by single-view score. Pelican-Sim 2.0 leads with 69.74.">
  </details>

  <details>
    <summary><strong>YAM</strong> · Certified leaderboards for Core and Long</summary>
    <p><strong>WorldOracle-Core · Short-horizon prediction</strong></p>
    <img src="assets/worldoracle_core_yam.png" width="100%" alt="WorldOracle-Core on YAM. Pelican-Sim 2.0 ranks first with a single-view score of 78.45, ahead of HWM-AC at 69.21.">
    <p><strong>WorldOracle-Long · Complete episodes</strong></p>
    <img src="assets/worldoracle_long_yam.png" width="100%" alt="WorldOracle-Long on YAM. Pelican-Sim 2.0 ranks first with a single-view score of 63.74, ahead of BWM at 54.73.">
  </details>

- **2026-12-13** — 🏆 **Pelican-Sim 2.0** ranks **#1** in both **T2** and **T3** on [WorldSimProbe](https://evophys.com/WorldSimProbe/#results)’s **RoboTwin** leaderboards.

  <table>
    <tr>
      <th width="50%">T2 · Control Coverage</th>
      <th width="50%">T3 · Source-Behavior Preservation</th>
    </tr>
    <tr>
      <td align="center"><strong>79.3 RMFA</strong> · 14.8 points ahead of Delta</td>
      <td align="center"><strong>76.7 RMFA</strong> · 2.6 points ahead of Delta</td>
    </tr>
    <tr>
      <td><img src="assets/worldsimprobe_t2_robotwin.png" alt="WorldSimProbe T2 on RoboTwin. Pelican-Sim 2.0 ranks first with 79.3 RMFA, followed by Delta with 64.5."></td>
      <td><img src="assets/worldsimprobe_t3_robotwin.png" alt="WorldSimProbe T3 on RoboTwin. Pelican-Sim 2.0 ranks first with 76.7 RMFA, followed by Delta with 74.1."></td>
    </tr>
  </table>

- **2026-12-13** — 🏆 Among 79 models on [TriWorldBench](https://www.triworldbench.com/#leaderboard), **Pelican-Sim 2.0** ranks **#1** in both<br>
  **Tri-View Consistency (87.68)** and **Task Alignment (87.65)**.

  <img src="assets/triworldbench_tri_view_consistency.png" width="49%" alt="TriWorldBench top five for Tri-View Consistency. Pelican-Sim 2.0 ranks first with 87.68."> <img src="assets/triworldbench_task_alignment.png" width="49%" alt="TriWorldBench top five for Task Alignment. Pelican-Sim 2.0 ranks first with 87.65.">

- **2026-12-10** — 🏆 [Pelican-Sim 1.0](https://github.com/Open-X-Humanoid/Pelican-Sim1.0) ranks **#1** on the [RoboQuiz T2 (Physical Foresight) leaderboard](https://roboquiz.github.io/?track=T2),
  averaging **59.2** across six capabilities. Its end-effector (EE) error of **8.2 mm** is the lowest on the track,
  **39% lower** than runner-up LingBot-VA’s 13.5 mm.

  <img src="assets/roboquiz_overall.png" width="100%" alt="RoboQuiz overview showing Pelican-Sim first on T2 with a six-capability average of 59.2, ahead of LingBot-VA at 57.6.">

  <details>
    <summary>View T2 prediction scores and end-effector errors</summary>
    <img src="assets/roboquiz_t2.png" width="100%" alt="RoboQuiz T2 leaderboard showing Pelican-Sim first with a prediction score of 58.3 and an EE error of 8.2 mm.">
  </details>
