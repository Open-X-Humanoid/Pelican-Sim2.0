# Pelican-Sim2.0

Code for paper: Pelican-Sim 2.0

## News

- **2026-12-14** — 🏆 **Pelican-Sim 2.0** ranks **#1** on all three [WorldOracle](https://worldoracle-benchmark.github.io/leaderboard.html) tracks for **AgiBot G2**.
  It earned the highest **single-view score** among **12 certified models** on each track.

  | Track | Pelican-Sim 2.0 | GE-Sim 2.0 (2nd) | Lead |
  | :--- | ---: | ---: | ---: |
  | [WorldOracle-Core](https://worldoracle-benchmark.github.io/leaderboard.html#leaderboard) | **78.73** | 73.20 | **+5.53** |
  | [WorldOracle-Policy](https://worldoracle-benchmark.github.io/leaderboard.html#policy-track) | **73.14** | 62.61 | **+10.53** |
  | [WorldOracle-Long](https://worldoracle-benchmark.github.io/leaderboard.html#long-horizon) | **69.74** | 62.57 | **+7.17** |

  <details>
    <summary>View all three WorldOracle leaderboards with the Certified filter selected</summary>
    <p><strong>WorldOracle-Core · Short-horizon prediction</strong></p>
    <img src="assets/worldoracle_core_agibot_g2.png" width="100%" alt="WorldOracle-Core on AgiBot G2, sorted by single-view score. Pelican-Sim 2.0 leads with 78.73.">
    <p><strong>WorldOracle-Policy · Policy rollouts</strong></p>
    <img src="assets/worldoracle_policy_agibot_g2.png" width="100%" alt="WorldOracle-Policy on AgiBot G2, sorted by single-view score. Pelican-Sim 2.0 leads with 73.14.">
    <p><strong>WorldOracle-Long · Complete episodes</strong></p>
    <img src="assets/worldoracle_long_agibot_g2.png" width="100%" alt="WorldOracle-Long on AgiBot G2, sorted by single-view score. Pelican-Sim 2.0 leads with 69.74.">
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
