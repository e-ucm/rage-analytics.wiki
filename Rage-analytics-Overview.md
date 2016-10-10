# RAGE Analytics environment

The RAGE Analytics Environment collects, analyzes and displays analytics data from games. It uses an authentication & authorization module so other RAGE server-side assets to enjoy single-sign on functionality and share data, and other RAGE clients to contact them conveniently and securely.

Rage-analytics is composed by several modules:

1. [[A2 | A2 overview]] - Authentication & Authorization
2. [[Rage-analytics Realtime | Real-time Overview]] - Default real-time analysis.
3. [[Rage-analytics Front-end | Front-end Overview]] - Analysis configuration and dashboards.
4. [[Rage-analytics Back-end | Back-end Overview]] - Data collection and analysis. Collects data sent by the tracker.

![architecture-3-style-unified-and-updated pptx](https://cloud.githubusercontent.com/assets/19714314/19107842/79857a0c-8aee-11e6-8566-9147a8dccb1b.png)
**Figure 1**.: RAGE modules include A2 which connects the different clientes (e.g. front-end) to the applications (e.g. back-end -Gleaner-) and the information stored in a Learning Record Store.

![architecture-3-style-unified-and-updated pptx 7](https://cloud.githubusercontent.com/assets/19714314/19107325/eede487c-8aeb-11e6-9b2a-7fd3184b14ec.png)
**Figure 2**.: overview of RAGE architecure and technologies. The client side contains the players, the analytics front-end (for students, teachers and developers) and the administration A2 front-end. A2 controls authentication and authorization of users and roles via a JSON Web Token. The different applications accessed via A2 include the analytics back-end, analysis and visualizations tools.

For more information you can check out the [[Quickstart]] guide.
Also, you can integrate the [[tracker]] in your code to start generating traces from your game.
