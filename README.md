<h1 align="center">Hi, I'm Amjad 👋</h1>

<h3 align="center">I founded a writers' club. Then I started teaching machines to read, talk and act.</h3>

<p align="center">
  AI Engineer · Software Engineer (Student Assistant) @ ABB · M.Sc. Artificial Intelligence & Machine Learning @ TU Darmstadt · Darmstadt, Germany
</p>

<p align="center">
  <a href="https://muhammed-amjad.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-muhammed--amjad.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="mailto:amjadshukkoor@gmail.com"><img src="https://img.shields.io/badge/Email-amjadshukkoor%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/muhammed-amjad-ma5/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Open%20to-full--time%20AI%20roles%20from%20April%202027-2ea44f?style=flat-square" alt="Open to full-time AI roles from April 2027">
</p>

---

### The short version

```python
amjad = {
    "builds":     ["LLM agents", "RAG pipelines", "knowledge graphs", "document pipelines", "full-stack apps"],
    "ships_to":   ["factory floors", "robots", "construction sites", "browsers", "phones"],
    "currently":  "Software Engineer (Student Assistant) @ ABB",
    "studies":    "M.Sc. AI & Machine Learning, TU Darmstadt (graduating March 2027)",
    "speaks":     {"English": "native level", "German": "basic, improving"},
    "looking_for": "a full-time AI / ML / software engineering role",
}
```

Most LLM demos stop at a chat window. Mine tend to end up attached to something physical: a CNC machine, a receptionist robot, an industrial asset, a road under construction. I like the part where the model has to be right because something real happens next.

### Me, in characters

```text
                                      =:....:::-=
                               -...........:....:.....:=
                          -..........:....::..:::--::=---===+
                     -..........................::::::::...--=
                 --::......:..........................::-.:=--:-+
               ::-:.......................................::--.::.=
              :::...............:.:::.....................::--=+++-:
             :.:.......:--==+++++++******+++++===-:..............:-=
            .:.....:-=+*#####***************########***++=:........-
           :-:.:..:=*#######***********+++********###%%@@@%*-:....::-
          .:=:::.:=#######*************************###%%%%%@%*-....--
          .-::..:=#%%%####************************######%%%%%%*:::.-+
          .--::-+#%%%%########*******************###%###%%%%%%*=--:-=
          .-==+*%@%%####%%%####*****************########%%%%%@%*==--+
          :+++%@@%#+=-:::----===++++++++++++****#####%%%%%%%%@@%*+--
          =*#%@@#+-:::...........::--===+++++===--:::::::-=+#%@@%*=
           =++:.:-+*%##***+==-:...:::::---=+=-:......:::::::::=%@*#
          .....%@#%%*+==---------:.........::..:----=++*#%%%*++..-
         -....%%*==:::::.....:..:=:.:**++%%..--........--=+#@#@@-....
        #-+-:.%#****+=---:::::::--+..=++++-.=*-::::....:----++###..-
        :.%*#.=@%##***++==---==++%-.-#*#%#..+%*+==----==++*++*%%-.
        +++:-@.-@@%#*+++++++++*#%-.+%#*#%@#..#@##**++++**####%@=.
         *-:=@%-:+#**+++++==++*=..#@####%%@%..=##****+****%%@#-.#
         #+#*%#%#=----=--:::-:::*@@%*****%@@@%-.--=++++++++=--##
          %**####*++==:.:-===*++==+**++**#%+=*%#+=:.:----==+*@%%
            =****==#+:.::::--........:::.....-==**++-:+**#####*
            :+=====#=..:....:::::....:-:......::::.:+:-++#*+**+
             :--:--==::......:+*=*===--=+=+++=:.....:=+***=-++-
              .-:..:--:.:-=++++**%*%@#*%@*#**=:.::.:-+**==-=+:
              ..:...::::-=+*%%*+++++**********##+::--==-----.
               ..::...::--=+**++++==+++++***##*+=::::::.--::
              -:.:.......:-====:::::::::--=+**+=:::::::::.-
           :....=........:-===+-:.:....::=++=--:::..:::.:
        :.......@+...:.....::::::::::::-===--:.:....:.:-
    =::.........%%*:..........:....:.....:::.:....:...%+-
...:-:..........+*##=..............................:+%@...+
:-=:............=+++**:....................:......:*%%@....=
-:..............-=+++++:........................:-#%#%*-:...=@#
................-==+++++=-:..................:=+######=*=...:+=...=#@       @
................:-==+++++++--...........:.-+**######+=*%=....-++-....--=*%@@@%%#
...............::-===+++====+===----:====+*+****##+=+#%#=.=..:-=+=-:..--:...=+#%
..........+...::-=====+++++++++++++++++++++++**+=:=#%%#*-.*@..-::=-:-.....-:...:
```

---

### What I've built

**🏭 Agentic AI for industrial assets — ABB (Master's thesis)**
An orchestrator-based agent framework that pulls from several data sources and returns one grounded, aggregated answer, built on an LLM-enhanced Asset Administration Shell environment with a Neo4j knowledge graph as its knowledge base.

**♻️ Digital product passport framework — ABB**
Designed and developed the digital framework for an AAS-based product passport supporting sustainable machine development. It is in use by ABB's automation team, and I'm back at ABB extending it to be more powerful and dynamic for industry experts.

**🚁 Raven: drone-based billing for road construction**
A web app that turns two drone surveys of a road site into an interim invoice German public clients can verify. I built the React/TypeScript front end (GeoTIFF flights and GAEB contract bills in, 15 checks before anything is billed, GAEB/PDF/CSV out) and designed the HTTP API to a GPU service running YOLO object detection.

**🧾 Desvio: integrity workbench for construction bills**
Checks bills of quantities for errors across Excel, CSV, GAEB, Word and scanned PDFs. I built the document extraction pipeline, the validation checks (arithmetic, totals, units, duplicates) with evidence for every finding, and the FastAPI + React reviewer workflow to confirm, correct and export them.

**🗣️ Talk to the machine — PTW, TU Darmstadt**
An LLM for an industrial machine's HMI: operators describe what they want in plain language, the model generates the G-code and answers questions about the machine.

**🤖 Norra, the receptionist robot**
A bilingual (German/English) receptionist app for the OrionStar GreetingBot Nova: visitor check-in, appointment booking, package delivery, badge printing and robot-guided wayfinding. FastAPI backend wired into Microsoft 365 calendars and email, with AgentOS speech plus local rule-based intent recognition so it keeps working when the cloud doesn't.

**🎬 Disjoint Temporal Branching — video understanding research**
Faster Video Moment Retrieval on long-form video by combining Video Parallel Scaling, training-free prompting (Chrono) and speculative decoding, with LLM debate explored as a way to merge parallel branches.

**🎤 TEDxTUDarmstadt website**
Led the redesign and development as IT & Operations Team Lead. The site brought in 250 registrations for the November 2025 event.

**❤️ Federated learning research — Qatar University**
Privacy-preserving arrhythmia detection on IoT devices, plus federated learning and a comparative ML study for small-signal stability in power systems.

---

### Toolbox

**AI / GenAI** &nbsp; PyTorch · RAG · LangChain · MCP · LLMOps · Vector Databases · NLP · Computer Vision (YOLO) · Federated Learning

**Web & Mobile** &nbsp; React · Next.js · TypeScript · Node.js · Express · Flask · FastAPI · React Native · Kotlin · Jetpack Compose

**Data** &nbsp; Neo4j · SQL · MongoDB · Firebase · Asset Administration Shell

**Also** &nbsp; Python · C++ · Java · Docker · MQTT · Figma · Agile Scrum

---

### A few things that say more than a skills list

- 🥇 **1st place**, Microsoft Summer Mini-Hackathon 2026 ("Wild Track" challenge)
- 🥇 **1st place**, CTRL Construction Hackathon 2026 ("Eyes in the Sky" challenge)
- ✍️ Founded the **Qatar University Writers' Club** and grew it to around 300 members, running workshops with partners including the US Embassy in Qatar
- 🎓 B.Sc. Computer Science, Qatar University: 4× Dean's List, 1× Vice President's List
- 📜 IBM RAG & Agentic AI · Stanford/DeepLearning.AI Machine Learning Specialization · Snowflake Data Engineering & Generative AI

---

### Why work with me

I can take an idea from a research paper to an interface someone actually uses, and I can explain it clearly to the people in between. I've led teams, started a community from zero, and worked across research labs, a startup and a global industrial company.

<p align="center">
  <b>If you're hiring for AI, ML or software engineering, I'd like to hear from you.</b><br>
  🌐 <a href="https://muhammed-amjad.vercel.app/">muhammed-amjad.vercel.app</a> &nbsp;·&nbsp; 📫 <a href="mailto:amjadshukkoor@gmail.com">amjadshukkoor@gmail.com</a>
</p>
