<h1 align="center">Hi 👋, I'm Paweł Wypych</h1>
<h3 align="center">Data Science MSc student specializing in Machine Learning, Algorithms, and data-driven systems.</h3>
<br><br>

## Featured Projects
### ♠️ Poker Adaptive Opponent Model ♠️

**Problem:**  
A fixed poker policy may perform differently against different playing styles. This project investigates whether online opponent classification and switching between pretrained specialist policies can improve performance over a single general policy in simplified heads-up Texas Hold’em.

**Approach:**  
- Built an experimental framework on top of PyPokerEngine
- Implemented tabular Monte Carlo, Q-learning, SARSA and Double Q-learning
- Trained a general policy and three specialists for tight, aggressive and calling opponents for each algorithm and training seed
- Developed a rule-based opponent classifier and adaptive policy selection, with a general-policy fallback for unknown or unclassified opponents
- Compared adaptive agents with general policies, family-informed Oracle agents and deterministic baselines
- Evaluated training opponents, unseen variants, stress-test strategies and learned agents in cross-play
- Used fixed experiment configurations, frozen models during evaluation, paired comparisons and seed-level confidence intervals
- Implemented a fail-fast, resumable pipeline with validation, automatic reports, learning curves and classifier-quality and seed-stability diagnostics

**Tech Stack:**  
Python, NumPy, Pandas, SciPy, PyPokerEngine, Matplotlib, pytest, Ruff

**Completed Evaluation:**
- Trained 80 policy models across four algorithms, four policy types and five training seeds
- Used 10,000 full games per model, with each game containing up to 100 hands
- Evaluated final learned agents using 1,000 games per matchup and training seed
- Completed all 33 stages of the training and initial evaluation pipeline and all 28 stages of the extended evaluation pipeline

**Key Findings:**  
- Adaptation benefited selected matchups, particularly against calling opponents. Three of four training-opponent macro comparisons supported adaptation without multiplicity correction, but none remained statistically significant after Holm correction.
- No systematic adaptation advantage carried over to the three unseen opponent variants.
- Q-learning achieved the highest macro-average profit in both cross-play groups. No algorithm performed best across all experimental settings.
- Classifier accuracy exceeded 98% among decisions assigned to a known opponent family. Coverage ranged from 76.52% to 97.60% across the six scripted opponents.
- All four main Oracle–adaptive confidence intervals included zero. This comparison did not establish equivalence or isolate the effects of classification errors, recognition delay and policy switching.
- Stress tests revealed limited robustness against always_raise, while tight opponents produced near-ceiling results that offered little differentiation between agents.

**Limitations:**

Findings are specific to the simplified environment and tested opponents. Limitations include five training seeds, unequal hand counts under fixed game budgets, cross-play restricted to matching seeds, and known engine issues involving postflop action order and some showdown ties.

🔗 [View Project](https://github.com/pawel00wypych/poker-adaptive-opponent-model)
<br><br>

## Algorithmic problems
<p align="left">
  <a href="https://leetcode.com/u/pawel00wypych/" target="_blank">
    <img src="https://leetcard.jacoblin.cool/pawel00wypych?theme=dark&font=Inter" height="150" alt="LeetCode Stats" />
  </a>
  <a href="https://github.com/pawel00wypych/neetcode-submissions-pawel00wypych">
    <img width="338" height="294" alt="image" src="https://github.com/user-attachments/assets/1ec2195f-15e4-405c-b6bc-99f9cfa998a2" />
  </a>
</p>
<br><br>

## Languages and Tools
<table>
  <tr>
    <td align="center"><strong>Languages</strong><br><br>
      <a href="https://www.python.org" target="_blank">
        <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="40"/>
      </a>
      <a href="https://www.java.com" target="_blank">
        <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" width="40"/>
      </a>
    </td>
    <td align="center"><strong>Data & ML</strong><br><br>
      <a href="https://pandas.pydata.org/" target="_blank">
        <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" width="40"/>
      </a>
      <a href="https://scikit-learn.org/" target="_blank">
        <img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" width="40"/>
      </a>
    </td>
    <td align="center"><strong>Databases</strong><br><br>
      <a href="https://www.postgresql.org" target="_blank">
        <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" width="40"/>
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><strong>DevOps</strong><br><br>
      <a href="https://www.docker.com/" target="_blank">
        <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" width="40"/>
      </a>
      <a href="https://www.linux.org/" target="_blank">
        <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" width="40"/>
      </a>
    </td>
    <td align="center"><strong>Frontend</strong><br><br>
      <a href="https://reactjs.org/" target="_blank">
        <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" width="40"/>
      </a>
      <a href="https://www.w3.org/html/" target="_blank">
        <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg" width="40"/>
      </a>
      <a href="https://www.w3schools.com/css/" target="_blank">
        <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg" width="40"/>
      </a>
    </td>
  </tr>
</table>
<br><br>

## Education

- 🎓 MSc in Data Science (2025 – present)  
  Cracow University of Technology

- 🎓 BSc in Computer Science (2020 – 2024)  
  Cracow University of Technology
<br><br>

## Connect with me
<p align="left">
<a href="https://linkedin.com/in/wypych-pawel" target="blank">
  <img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="www.linkedin.com/in/wypych-pawel" height="60" width="70" /></a>
</p>
