# IT3012 - Lecture 02: Introduction to Intelligent Agents
## Comprehensive Practice Question Bank (40 Questions)

---

### PART 1: SINGLE ANSWER QUESTIONS (Questions 1 – 25)
*Rule: Choose the single best answer among the 5 choices.*

---

#### Question 1
What is the precise structural cycle that governs the agent-environment interaction loop?
* A) Actuators receive percepts $\rightarrow$ Agent computes actions $\rightarrow$ Sensors execute actions on the environment.
* B) Environment emits actions $\rightarrow$ Sensors process code $\rightarrow$ Actuators alter the internal state.
* C) Sensors capture percepts from the environment $\rightarrow$ Agent processes data to choose an action $\rightarrow$ Actuators execute the action on the environment.
* D) Agent Program queries internal memory $\rightarrow$ Agent Function maps goals $\rightarrow$ Sensors update actuators.
* E) Environment triggers actuators $\rightarrow$ Internal state evaluates utility $\rightarrow$ Sensors record performance.

**Correct Answer:** **C**  
**Explanation (සිංහලෙන්):** Agent කෙනෙක් පරිසරය සමඟ අන්තර්ක්‍රියා කරන්නේ මූලික චක්‍රයක් ඔස්සේය: පළමුව Sensors මඟින් පරිසරයෙන් දත්ත (percepts) ලබා ගනී, පසුව agent විසින් එම දත්ත සකස් කර ක්‍රියාවක් තෝරා ගනී, අවසානයේ Actuators මඟින් එම ක්‍රියාව පරිසරය තුළ ක්‍රියාත්මක කරයි.

---

#### Question 2
How is a **percept** formally distinguished from a **percept sequence**?
* A) A percept represents all past actions, while a percept sequence represents future environmental states.
* B) A percept is the raw sensory input at a single discrete instant, while a percept sequence is the complete cumulative history of all percepts received to date.
* C) A percept is processed solely by actuators, whereas a percept sequence is stored only in hardware sensors.
* D) A percept sequence is a continuous analog wave, while a percept is a discrete binary integer.
* E) A percept is an abstract mathematical set $P^*$, whereas a percept sequence is a single element of $A$.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Percept එකක් යනු එක් නිශ්චිත මොහොතකදී agent ගේ සංවේදකවලට (sensors) ලැබෙන ක්ෂණික ආදානයයි. Percept Sequence එකක් යනු agent ක්‍රියාත්මක වූ මොහොතේ සිට වත්මන් මොහොත දක්වා ලැබුණු සියලුම percept වල සම්පූර්ණ ඓතිහාසික එකතුවයි.

---

#### Question 3
Mathematically, the **Agent Function** $f$ is defined as a mapping from:
* A) $f: A \rightarrow P$
* B) $f: P \rightarrow A^*$
* C) $f: P^* \rightarrow A$
* D) $f: A^* \rightarrow P^*$
* E) $f: P \times A \rightarrow E$

**Correct Answer:** **C**  
**Explanation (සිංහලෙන්):** Agent Function එක යනු වියුක්ත ගණිතමය ආකෘතියකි. එය මෙතෙක් ලැබී ඇති සියලුම percept ඉතිහාසයන්ගෙන් යුත් කුලකය ($P^*$) ලබාගත හැකි ක්‍රියාවන්ගේ කුලකය ($A$) වෙත සිතියම්ගත කරයි ($f: P^* \rightarrow A$).

---

#### Question 4
What prevents the direct physical deployment of an ideal Agent Function onto computer hardware?
* A) Actuators cannot interpret mathematical functions without human intervention.
* B) An agent function has an infinite mathematical domain ($P^*$) representing every possible sequence history.
* C) Mathematical functions cannot interface with digital communication buses or API endpoints.
* D) The set of actions $A$ in physical environments is always non-computable and imaginary.
* E) Hardware processors can only execute analog biological signals, not mathematical mappings.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Agent Function එකක domain එක වන $P^*$ යනු අනන්ත වූ ඉතිහාස එකතුවකි. පරිගණක දෘඩාංගයකට (hardware) එවැනි අනන්ත ප්‍රමාණයක් සෘජුව ගබඩා කර ක්‍රියාත්මක කළ නොහැකි බැවින්, ඒ වෙනුවට internal memory භාවිත කරමින් ක්‍රියා කරන Agent Program එකක් යොදා ගනී.

---

#### Question 5
Which equation correctly defines the composition of an Intelligent Agent?
* A) Intelligent Agent = Sensors + Actuators + Environment
* B) Intelligent Agent = Percept Sequence + Utility Function
* C) Intelligent Agent = Agent Architecture + Agent Program
* D) Intelligent Agent = Performance Measure + Operational Environment
* E) Intelligent Agent = Reflex Rules + Learning Goals

**Correct Answer:** **C**  
**Explanation (සිංහලෙන්):** බුද්ධිමත් ඒජන්තයෙකු (Intelligent Agent) සෑදෙන්නේ භෞතික දෘඩාංග හා උපාංග වන Agent Architecture එක සහ ඒ මත ධාවනය වන මෘදුකාංග තර්කනය වන Agent Program එක එකතු වීමෙනි.

---

#### Question 6
For an automated Web-Crawling Spider Bot, which of the following is classified as a **Sensor**?
* A) Transmitting HTTP POST payloads
* B) Updating database target URL queues
* C) Dispatching outgoing TCP/IP connection requests
* D) Incoming HTTP response status headers (e.g., 200 OK, 404 Not Found)
* E) Writing extracted text records to permanent disk storage

**Correct Answer:** **D**  
**Explanation (සිංහලෙන්):** Web Crawler යනු software agent කෙනෙකි. මෙහිදී ජාලයෙන් නැවත ලැබෙන දත්ත වන HTTP response headers, HTML stream ආදිය සංවේදක (Sensors/Inputs) වන අතර, පිටතට යවන ඉල්ලීම් සහ දත්ත ගබඩා කිරීම් Actuators වේ.

---

#### Question 7
What is the fundamental rule for designing an objective **Performance Measure**?
* A) It must evaluate how computationally intensive the agent's internal program is.
* B) It must measure changes in the external environment state, not the internal processing state or busywork of the agent.
* C) It should track the number of actions executed per second regardless of outcome.
* D) It must evaluate the agent's internal memory efficiency and line count of code.
* E) It should reward the agent for repeating basic maintenance cycles as frequently as possible.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Performance measure එකක් සැමවිටම මැනිය යුත්තේ බාහිර පරිසරයේ සිදුවන සැබෑ වෙනස සහ සාර්ථකත්වයයි. ඒජන්තයාගේ අභ්‍යන්තර කාර්යබහුලත්වය හෝ ක්‍රියාත්මක කළ වාර ගණන මැනීමෙන් පද්ධතිය රැවටීමට (exploit) ලක්විය හැක.

---

#### Question 8
In the classic Vacuum World, giving $+1$ point every time the vacuum collects dirt leads to an exploitation because:
* A) The agent will shut down to conserve battery power.
* B) The agent will clean dirt, dump it back out, and vacuum it repeatedly to accumulate infinite points.
* C) The sensors will burn out due to continuous signal transmission.
* D) The environment becomes completely unobservable to the agent's infrared proximity sensor.
* E) The agent will attempt to vacuum outside the two-room grid space.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** කුණු එකතු කරන සෑම වාරයකටම ලකුණු දුනහොත්, agent එම කුණු බිමට හලා නැවත නැවත එකතු කරමින් ලකුණු උපරිම කර ගැනීමට බලයි (loophole exploitation). එබැවින් ලකුණු දිය යුත්තේ කාමරය පිරිසිදුව පවතින කාලයටයි.

---

#### Question 9
How does **rationality** fundamentally differ from **omniscience**?
* A) Rationality guarantees perfection in all environments, whereas omniscience is subject to random error.
* B) Omniscience requires knowing the actual outcome of actions beforehand, while rationality maximizes expected performance based on the percept sequence to date.
* C) Omniscience is achievable on standard microprocessors, but rationality requires quantum computing.
* D) Rationality applies only to single-agent games, while omniscience is restricted to multi-agent domains.
* E) Rational agents ignore incoming percepts, while omniscient agents rely solely on past logs.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Omniscience යනු සියල්ල දන්නා බවයි (අනාගතයේ සිදුවන දේ පවා කලින්ම නිවැරදිව දැන සිටීම). නමුත් Rationality යනු තමන්ට ඒ මොහොත දක්වා ලැබී ඇති දත්ත අනුව අපේක්ෂිත උපරිම සාර්ථකත්වය ලබා ගැනීමට තාර්කිකව තීරණ ගැනීමයි.

---

#### Question 10
An autonomous delivery drone inspects its flight path, confirms clear conditions via radar, proceeds, and is suddenly destroyed by a micro-meteorite. Was the drone's decision irrational?
* A) Yes, because a truly rational agent never suffers hardware failure or destruction.
* B) Yes, because the drone should have anticipated all celestial phenomena.
* C) No, because rationality is evaluated relative to what was perceivable from the available percept sequence, not by unavoidable bad luck.
* D) No, provided the drone was operating inside a completely continuous, static environment.
* E) Yes, because any action yielding zero utility is by definition mathematically irrational.

**Correct Answer:** **C**  
**Explanation (සිංහලෙන්):** එම තීරණය සම්පූර්ණයෙන්ම තාර්කික (rational) වේ. මන්දයත් agent කෙනෙකුගේ තීරණය මනින්නේ එම අවස්ථාවේ එහි සංවේදකවලට ලබාගත හැකිව තිබූ දත්ත මත මිස, කලින් දැනගත නොහැකි වූ අහඹු අවාසනාවන්ත සිදුවීම් (unperceivable bad luck) මත නොවේ.

---

#### Question 11
Why must an agent perform **Information Gathering (Exploration)**?
* A) To satisfy the PEAS actuator requirements of hardware devices.
* B) To execute actions explicitly aimed at modifying and enriching future percept sequences.
* C) To eliminate the need for an internal performance measure.
* D) To force dynamic environments to become static.
* E) To convert a continuous state space directly into a single discrete integer.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Agent කෙනෙක් තොරතුරු ගවේෂණය (exploration) කරන්නේ ඉදිරියේදී ලැබෙන percept sequences වඩාත් නිවැරදි සහ පොහොසත් කර ගැනීමටයි (උදා: නොදන්නා කාමරයක් පරීක්ෂා කර සිතියමක් සකස් කර ගැනීම).

---

#### Question 12
An AI system lacks **true autonomy** if its behavior:
* A) Relies solely on built-in designer rules rather than learning and adapting from its own experience.
* B) Operates in a stochastic and multi-agent environment.
* C) Utilizes floating-point continuous coordinates instead of discrete grid states.
* D) Fails to defeat a reigning human champion in complex board games.
* E) Connects to digital network sockets rather than physical servo motors.

**Correct Answer:** **A**  
**Explanation (සිංහලෙන්):** පද්ධතියක් තමන්ගේ අත්දැකීම් සහ ලැබෙන percepts මඟින් ඉගෙන නොගෙන, නිර්මාණකරු මුලින්ම ලියාදුන් නීති (pre-programmed designer rules) මත පමණක් මුළුමනින්ම යැපේ නම්, එම ඒජන්තයාට සැබෑ ස්වාධීනත්වයක් (true autonomy) නොමැත.

---

#### Question 13
In the **PEAS** framework, what does the acronym represent?
* A) Program, Execution, Action, Sensors
* B) Performance Measure, Environment, Actuators, Sensors
* C) Perception, Entity, Actuator, State
* D) Processing, Environment, Automation, Strategy
* E) Performance standard, Epoch, Agent, Software

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** PEAS යනු Performance Measure (කාර්යසාධන මිම්ම), Environment (පරිසරය), Actuators (ක්‍රියාකාරක), සහ Sensors (සංවේදක) යන පද හතරේ කෙටි යෙදුමයි.

---

#### Question 14
For an **Automated Taxi Driver**, which of the following is classified as an **Actuator**?
* A) LiDAR scanner and GPS receiver
* B) Roads, pedestrians, and surrounding vehicular traffic
* C) Accelerator pedal, steering gear, and brake pads
* D) Speedometer and engine temperature gauge
* E) Minimizing passenger transit duration and fuel expenditure

**Correct Answer:** **C**  
**Explanation (සිංහලෙන්):** Automated Taxi එකක Actuators (ක්‍රියාවන් සිදුකරන කොටස්) වන්නේ Accelerator, Steering wheel, Brakes, Horn සහ Signals වේ. (LiDAR, GPS යනු Sensors වන අතර පාරවල්, රථවාහන යනු Environment එකයි).

---

#### Question 15
An environment is classified as **Fully Observable** if:
* A) The agent's sensors detect every relevant aspect of the environment state at each decision point.
* B) The agent possesses infinite computational power and memory storage.
* C) The environment remains completely frozen while the agent computes its move.
* D) The transition to the next state is governed by deterministic differential equations.
* E) Multiple competing agents broadcast their private internal states to a shared network bus.

**Correct Answer:** **A**  
**Explanation (සිංහලෙන්):** Fully Observable පරිසරයකදී agent ගේ සංවේදකවලට ඕනෑම මොහොතක තීරණයක් ගැනීමට අදාළ වන පරිසරයේ සියලුම තොරතුරු සම්පූර්ණයෙන්ම සහ නිවැරදිව දැකගත හැක (උදා: Chess).

---

#### Question 16
Why is **Poker** classified as a **Partially Observable** environment?
* A) The betting rounds occur in continuous real time.
* B) Opponents' private pocket cards are hidden from the agent's sensors.
* C) The deck contains an infinite number of discrete cards.
* D) The game rules change dynamically after every hand dealt.
* E) Players are not permitted to use mathematical calculations.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Poker ක්‍රීඩාවේදී අනෙක් ක්‍රීඩකයන් සතු කාඩ්පත් (hidden cards) අපගේ සංවේදකවලට නොපෙනී සඟවා ඇති බැවින් එය Partially Observable පරිසරයක් වේ.

---

#### Question 17
Under partial observability, why might an agent perceive a strictly **deterministic** environment as **stochastic**?
* A) Because the agent's actuators will occasionally refuse to execute valid commands.
* B) Because missing information and unperceived latent variables make transitions appear unpredictable.
* C) Because deterministic environments always become dynamic over long time intervals.
* D) Because the agent function cannot evaluate continuous mathematical equations.
* E) Because competing agents intentionally alter the laws of physics.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** පරිසරයේ සියලු විචල්‍යයන් දැකගත නොහැකි වූ විට (partially observable), පරිසරයේ නීති තනිකරම deterministic වුවද, සැඟවුණු විචල්‍යයන් නිසා සිදුවන වෙනස්කම් agent ට පෙනෙන්නේ අහඹු (stochastic/unpredictable) සිදුවීම් ලෙසිනි.

---

#### Question 18
An environment is defined as **Episodic** if:
* A) Current decisions permanently constrain and alter future states and available utility.
* B) The environment is divided into independent atomic episodes where the outcome of the current action has zero impact on future episodes.
* C) The agent must formulate 40-step lookahead search trees before executing an action.
* D) Other competitive agents actively change the transition probabilities between steps.
* E) The clock continues ticking while the agent evaluates its algorithm.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Episodic පරිසරයකදී කාර්යය ස්වාධීන කථාංග (independent episodes) වලට බෙදී පවතී. වත්මන් අවස්ථාවේ ගන්නා තීරණය මඟින් අනාගත අවස්ථාවන්හි තත්වය වෙනස් නොකරයි (උදා: කර්මාන්තශාලාවක කැඩුණු බඩු තෝරා වෙන් කිරීම).

---

#### Question 19
An environment is **Semidynamic** if:
* A) The environment changes continuously, but the agent's score remains unaffected.
* B) The physical environment does not change with time, but the agent's performance score decreases as calculation time elapses.
* C) The environment switches alternately between single-agent and multi-agent modes.
* D) Exactly half of the state variables are continuous while the other half are discrete.
* E) The designer manually modifies the agent program during production runs.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Agent කෙනෙක් තීරණයක් ගැනීමට කල්පනා කරන අතරතුර පරිසරයේ කිසිදු භෞතික වෙනසක් සිදු නොවුණද, ගතවන කාලය නිසා ලැබෙන ලකුණු ප්‍රමාණය (score) අඩු වේ නම් එය Semidynamic වේ (උදා: Chess clock සහිත ක්‍රීඩාව).

---

#### Question 20
Which environmental dimension distinguishes between finite, countable state spaces and continuous, fluidly infinite numerical parameters?
* A) Episodic vs. Sequential
* B) Static vs. Dynamic
* C) Known vs. Unknown
* D) Discrete vs. Continuous
* E) Single-Agent vs. Multi-Agent

**Correct Answer:** **D**  
**Explanation (සිංහලෙන්):** පරිසරයක පවතින තත්වයන් (states), කාලය සහ ක්‍රියාවන් ගණනය කළ හැකි නිශ්චිත අගයන් නම් එය Discrete වන අතර, අඛණ්ඩව වෙනස්වන දශම අගයන් (fluid continuous values) නම් එය Continuous වේ.

---

#### Question 21
What is the core distinction between a **Known** environment and an **Unknown** environment?
* A) Whether the agent can perceive physical obstacles through its sensors.
* B) Whether the designer/agent knows the underlying rules and state transition laws of the world.
* C) Whether the environment contains friendly cooperative agents or aggressive competitors.
* D) Whether the task operates on episodic epochs or sequential trajectories.
* E) Whether the agent program is written in an interpreted or compiled programming language.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Known පරිසරයකදී ලෝකයේ නීති සහ ක්‍රියාවක් කළ විට සිදුවන ප්‍රතිඵලය (transition model) agent හොඳින් දනී. Unknown පරිසරයකදී එම නීති නොදන්නා බැවින් අත්හදා බැලීම් හා ඉගෙනුම් ඇල්ගොරිතම මඟින් එය ඉගෙන ගත යුතුය.

---

#### Question 22
Which of the following real-world applications represents the **absolute pinnacle of environmental complexity** according to the 7 dimensions?
* A) Sudoku puzzle solver
* B) Backgammon game engine
* C) Autonomous Taxi Driving
* D) Image-based email spam classifier
* E) Automated crossword puzzle filler

**Correct Answer:** **C**  
**Explanation (සිංහලෙන්):** Autonomous Taxi Driving යනු Partially observable, Multi-agent, Stochastic, Sequential, Dynamic, සහ Continuous වන බැවින් එය පරිසර මානයන් 7 ම ඔස්සේ නිර්මාණය කිරීමට ඇති අතිශය සංකීර්ණතම පද්ධතියයි.

---

#### Question 23
In an **Email Spam Filtering Agent**, why is the environment classified as **Episodic**?
* A) The agent must plan its responses 20 moves into the future.
* B) Classifying one email as spam has no mechanical bearing on whether the next received email is spam.
* C) The email text continuously morphs while the spam filter evaluates headers.
* D) Senders actively alter the laws of the TCP/IP stack in real time.
* E) The spam filter coordinates cooperatively with external mail servers.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Spam filter එකකට ලැබෙන සෑම ඊමේල් එකක්ම එකිනෙකට ස්වාධීන තීරණයකි. එක් ඊමේල් එකක් ස්පෑම් ලෙස නම් කිරීම ඊළඟට ලැබෙන ඊමේල් එකේ තත්වයට සෘජු බලපෑමක් නොකරන බැවින් එය Episodic වේ.

---

#### Question 24
In the Learning Agent architecture, which component is responsible for evaluating sensor data against an external performance standard to generate learning feedback?
* A) Learning element
* B) Performance element
* C) Problem generator
* D) Critic
* E) Actuator bus

**Correct Answer:** **D**  
**Explanation (සිංහලෙන්):** Learning Agent ගෘහ නිර්මාණ ශිල්පයේදී (Slide 35), පිටතින් ලබා දී ඇති Performance Standard එකට අනුව සංවේදක දත්ත පරීක්ෂා කර, ඒජන්තයා කොතරම් සාර්ථකදැයි Learning Element වෙත feedback ලබා දෙන්නේ **Critic** මඟිනි.

---

#### Question 25
In the Learning Agent architecture, what is the specific role of the **Problem Generator**?
* A) To execute reflex actions directly onto physical motors.
* B) To suggest exploratory actions that will lead to new, informative experiences even if sub-optimal in the short term.
* C) To penalize the agent whenever an invalid state transition occurs.
* D) To convert continuous radar readings into discrete boolean flags.
* E) To calculate the mathematical agent function $f: P^* \rightarrow A$ using infinite memory.

**Correct Answer:** **B**  
**Explanation (සිංහලෙන්):** Problem Generator හි කාර්යය වන්නේ ඒජන්තයාට අලුත් අත්දැකීම් ලබාගත හැකි, ගවේෂණාත්මක (exploratory) නව අභියෝග සහ ක්‍රියාවන් යෝජනා කිරීමයි.

---

### PART 2: MULTI-CHOICE QUESTIONS (Questions 26 – 40)
*Rule: Select ALL correct answers. (Note: Incorrect selections carry negative marks; minimum question score is 0).*

---

#### Question 26
Which of the following statements correctly describe the differences between an **Agent Function** and an **Agent Program**? *(Select all that apply)*
* A) The Agent Function is an abstract mathematical mapping over $P^* \rightarrow A$.
* B) The Agent Program is a concrete algorithmic implementation running on physical hardware.
* C) The Agent Function accepts only the current instantaneous percept and maintains internal memory.
* D) The Agent Program takes the current percept as input and tracks history using internal state variables.
* E) The Agent Architecture supplies the software logic, while the Agent Program supplies the physical sensors.

**Correct Answers:** **A, B, D**  
**Explanation (සිංහලෙන්):**
* A සහ B නිවැරදිය: Agent function යනු න්‍යායාත්මක ගණිතමය ආකෘතියක් වන අතර Agent program යනු පරිගණකයක ධාවනය වන සැබෑ කේතයයි.
* C වැරදිය: වත්මන් percept එක පමණක් ගෙන මතකය තබා ගන්නේ Agent Program එකයි.
* D නිවැරදිය: Agent program එක වත්මන් percept ආදානය කරගෙන internal memory මඟින් ඉතිහාසය හසුරුවයි.
* E වැරදිය: Architecture යනු භෞතික hardware වන අතර Program යනු software logic වේ.

---

#### Question 27
Which of the following pairings correctly match an agent manifestation to its valid **Sensors** and **Actuators**? *(Select all that apply)*
* A) **Biological Human:** Sensors = Eyes, ears, skin; Actuators = Hands, legs, vocal cords.
* B) **Hardware Robotics:** Sensors = Cameras, LiDAR, gyroscopes; Actuators = Electric motors, hydraulic limbs.
* C) **Pure Software Bot:** Sensors = Keystroke logs, incoming network packets; Actuators = Terminal output, outgoing HTTP payloads.
* D) **Biological Human:** Sensors = Hands, muscles; Actuators = Retinas, cochlea.
* E) **Hardware Robotics:** Sensors = Wheels, pneumatic grippers; Actuators = Sonar transceivers, infrared diodes.

**Correct Answers:** **A, B, C**  
**Explanation (සිංහලෙන්):**
* A, B, C නිවැරදිය: මිනිසාගේ, රොබෝවරුන්ගේ සහ මෘදුකාංග bot ලාගේ සංවේදක (Sensors) සහ ක්‍රියාකාරක (Actuators) නිවැරදිව ගලපා ඇත.
* D සහ E වැරදිය: ඒවායේ සංවේදක සහ ක්‍රියාකාරක අනිත් පැත්තට මාරු කර දක්වා ඇත.

---

#### Question 28
Which of the following statements about **Performance Measures** are **CORRECT**? *(Select all that apply)*
* A) An objective performance measure evaluates the external environment rather than internal computational cycles.
* B) Designing a metric based on internal machine activity prevents rational exploitation.
* C) In a vacuum cleaner environment, rewarding the number of hours the room remains completely clean is a sound external metric.
* D) Giving positive rewards for collecting dirt patches encourages the agent to clean and re-soil the floor perpetually.
* E) Performance measures should be designed entirely by the agent through self-reflection.

**Correct Answers:** **A, C, D**  
**Explanation (සිංහලෙන්):**
* A, C, D නිවැරදිය: නිවැරදි මිනුමක් මඟින් මනින්නේ බාහිර පරිසරයේ තත්වයයි (කාමරය පිරිසිදුව තිබූ කාලය). අභ්‍යන්තර කාර්යය මැනීමෙන් (කුණු එකතු කළ වාර ගණන) agent කුණු හලා නැවත එකතු කිරීමේ වංචනික ක්‍රියාවලියකට පෙළඹේ.
* B සහ E වැරදිය: අභ්‍යන්තර දේ මැනීම exploitation ඇති කරයි; performance measure එක නිර්මාණය කරන්නේ පද්ධති නිර්මාණකරු විසිනි.

---

#### Question 29
Which of the following statements accurately characterize **Rationality** in artificial intelligence? *(Select all that apply)*
* A) Rationality depends on the agent's percept sequence up to the present moment.
* B) A rational agent is guaranteed to achieve victory against every possible opponent regardless of computational limits.
* C) Rationality aims to maximize expected performance, not actual success in the presence of unperceivable random interference.
* D) Rationality demands exploration and information gathering when the agent has incomplete knowledge.
* E) A rational agent requires flawless omniscience regarding future environmental states.

**Correct Answers:** **A, C, D**  
**Explanation (සිංහලෙන්):**
* A, C, D නිවැරදිය: Rationality රඳා පවතින්නේ ලැබුණු percept sequence මතය; එයින් උපරිම බලාපොරොත්තු වන ප්‍රතිඵලය ලබා ගැනීමට තැත් කරයි; නොදන්නා කරුණු සෙවීමට exploration කරයි.
* B සහ E වැරදිය: Rationality යනු සර්වබලධාරී බව (omniscience) නොවේ; අනපේක්ෂිත දේ හමුවේ හෝ ප්‍රබල ප්‍රතිවාදියෙකු හමුවේ පරාජය විය හැක.

---

#### Question 30
Which of the following environments are correctly classified as **Partially Observable**? *(Select all that apply)*
* A) **Poker** (due to hidden opponent cards)
* B) **Standard Chess** (all pieces on 64 squares visible)
* C) **Autonomous Taxi Driving** (due to traffic occluded around blind street corners)
* D) **Medical Diagnosis** (due to unseen internal physiological states and symptom ambiguities)
* E) **Sudoku Solving** (all given initial numbers visible on the printed puzzle)

**Correct Answers:** **A, C, D**  
**Explanation (සිංහලෙන්):**
* A, C, D නිවැරදිය: Poker (සැඟවුණු කාඩ්), Taxi Driving (වංගු සහ බාධක නිසා නොපෙනෙන වාහන) සහ Medical Diagnosis (ශරීරය තුළ ඇති සැඟවුණු රෝග තත්ව) සියල්ල partially observable වේ.
* B සහ E වැරදිය: Chess සහ Sudoku හි සියලු තොරතුරු ඕනෑම මොහොතක පෙනෙන බැවින් ඒවා Fully Observable වේ.

---

#### Question 31
Which of the following task environments are **Multi-Agent Competitive**? *(Select all that apply)*
* A) A single-player Crossword Puzzle solver
* B) A two-player Chess match
* C) A high-stakes Poker tournament
* D) Autonomous vehicles coordinating speed in a tight highway platooning convoy
* E) Automated assembly arm sorting defective gears on an isolated conveyer

**Correct Answers:** **B, C**  
**Explanation (සිංහලෙන්):**
* B සහ C නිවැරදිය: Chess සහ Poker වලදී ප්‍රතිවාදියා තමන්ව පරාජය කිරීමට උත්සාහ කරන බැවින් ඒවා Competitive Multi-Agent වේ.
* A සහ E Single-agent වේ; D යනු එකිනෙකා සහයෝගයෙන් ක්‍රියා කරන Cooperative Multi-Agent අවස්ථාවකි.

---

#### Question 32
Which of the following environmental configurations are correctly classified as **Deterministic**? *(Select all that apply)*
* A) Standard Chess (moving a piece has an exact, static, rule-governed outcome)
* B) Driving a taxi on an icy highway during a rainstorm
* C) Backgammon (dice rolls determine legal move options)
* D) Sudoku puzzle solving
* E) Monopoly board gameplay

**Correct Answers:** **A, D**  
**Explanation (සිංහලෙන්):**
* A සහ D නිවැරදිය: Chess සහ Sudoku වලදී කිසිදු අහඹු සිදුවීමක් නැත; ගන්නා ක්‍රියාවට නියත නිශ්චිත ප්‍රතිඵලයක් ලැබේ (Deterministic).
* B, C, E වැරදිය: ලිස්සන සුළු පාරවල් සහ කැට පෙරළීම (dice rolls) නිසා ඒවා Stochastic (සම්භාවිතාමය/අහඹු) වේ.

---

#### Question 33
Which of the following statements about **Episodic** vs. **Sequential** environments are **CORRECT**? *(Select all that apply)*
* A) In episodic environments, short-term actions do not affect the performance of subsequent episodes.
* B) Chess is episodic because each move is evaluated as an isolated turn.
* C) Part defect sorting on a conveyor belt is episodic.
* D) Sequential environments demand forward planning, search trees, and projection.
* E) In sequential environments, a poor early decision can irreversibly harm future performance scores.

**Correct Answers:** **A, C, D, E**  
**Explanation (සිංහලෙන්):**
* A, C, D, E නිවැරදිය: Episodic පරිසරවල වත්මන් තීරණය අනාගතයට බලපාන්නේ නැත (උදා: Part sorting). නමුත් Sequential වලදී මුලින් ගන්නා වැරදි තීරණයක් අවසානය දක්වා බලපාන බැවින් දුරදිග සිතා සැලසුම් (planning) කළ යුතුය.
* B වැරදිය: Chess යනු මුලදී කරන වැරදි පියවරක් අගදී පරාජයට හේතුවන සම්භාව්‍ය Sequential ක්‍රීඩාවකි.

---

#### Question 34
Which of the following environments are classified as **Dynamic**? *(Select all that apply)*
* A) Autonomous Taxi Driving
* B) Standard Chess played with no time limit
* C) Oil Refinery Chemical Process Control
* D) A crossword puzzle solver running in an offline console
* E) Robotic Soccer (RoboCup)

**Correct Answers:** **A, C, E**  
**Explanation (සිංහලෙන්):**
* A, C, E නිවැරදිය: Taxi Driving, Refinery Control, සහ Robotic Soccer වලදී agent කල්පනා කරමින් සිටින විටත් ලෝකය අඛණ්ඩව වෙනස් වන බැවින් ඒවා Dynamic වේ.
* B සහ D Static වේ; agent තීරණය ගන්නා තුරු පරිසරය නිශ්චලව පවතී.

---

#### Question 35
Which of the following environments represent **Continuous** state or action spaces? *(Select all that apply)*
* A) Driving an autonomous vehicle (steering wheel micro-angles and continuous velocity)
* B) Chess (64 discrete board squares and a finite list of legal moves)
* C) Oil refinery control (continuous temperature, pressure, and fluid flow values)
* D) Monopoly (40 discrete squares and integer money balances)
* E) Robot arm trajectory tracking in 3D Euclidean space

**Correct Answers:** **A, C, E**  
**Explanation (සිංහලෙන්):**
* A, C, E නිවැරදිය: වේගය, සුක්කානම් කෝණ, උෂ්ණත්වය, පීඩනය සහ ත්‍රිමාණ අවකාශ ඛණ්ඩාංක යනු අඛණ්ඩව වෙනස්වන අගයන් (Continuous) වේ.
* B සහ D Discrete වේ; ඒවායේ ඇත්තේ ගණනය කළ හැකි සීමිත කොටු සංඛ්‍යාවකි.

---

#### Question 36
Under the PEAS model for an **Interactive English Tutor**, which of the following assignments are **CORRECT**? *(Select all that apply)*
* A) **Performance Measure:** Maximize student test scores, learning efficiency, and satisfaction.
* B) **Environment:** Students, testing portal interface, and curriculum databases.
* C) **Actuators:** Screen display, personalized exercise generation, feedback prompts.
* D) **Sensors:** Accelerator pedal, LiDAR, GPS antenna.
* E) **Environment:** Steering mechanism and disc brakes.

**Correct Answers:** **A, B, C**  
**Explanation (සිංහලෙන්):**
* A, B, C නිවැරදිය: Interactive Tutor කෙනෙකුගේ Performance, Environment, සහ Actuators නිවැරදිව දක්වා ඇත.
* D සහ E වැරදිය: ඒවා ස්වයංක්‍රීය වාහන වලට අදාළ අංග වේ.

---

#### Question 37
Under the PEAS model for a **Medical Diagnosis System**, which of the following assignments are **CORRECT**? *(Select all that apply)*
* A) **Sensors:** Keystroke entries of symptoms, patient electronic health charts, lab test values.
* B) **Actuators:** Displaying diagnostic questions, outputting drug prescription recommendations, generating referral requests.
* C) **Performance Measure:** Maximize patient health outcomes, minimize treatment financial costs, minimize diagnostic errors.
* D) **Environment:** Physical roads, traffic signals, and weather patterns.
* E) **Sensors:** Hydraulic grippers and pneumatic steering valves.

**Correct Answers:** **A, B, C**  
**Explanation (සිංහලෙන්):**
* A, B, C නිවැරදිය: වෛද්‍ය රෝග විනිශ්චය පද්ධතියක රෝග ලක්ෂණ සහ charts යනු Sensors වන අතර, ප්‍රතිකාර යෝජනා කිරීම Actuators වේ. රෝගියා සුවපත් කිරීම Performance measure වේ.
* D සහ E වැරදිය: ඒවා වාහන සහ රොබෝවරුන්ට අදාළ වේ.

---

#### Question 38
According to the Complexity Matrix in Lecture 02, which of the following correctly classify the **Sudoku** environment? *(Select all that apply)*
* A) Fully Observable
* B) Single-Agent
* C) Deterministic
* D) Dynamic
* E) Continuous

**Correct Answers:** **A, B, C**  
**Explanation (සිංහලෙන්):**
* A, B, C නිවැරදිය: Sudoku යනු සියල්ල පෙනෙන (Fully Observable), තනිව ක්‍රීඩා කරන (Single-Agent), අහඹු සිදුවීම් නැති (Deterministic), සහ කාලයත් සමඟ වෙනස් නොවන (Static) Discrete පරිසරයකි.
* D සහ E වැරදිය: එය Dynamic හෝ Continuous නොවේ (Static සහ Discrete වේ).

---

#### Question 39
According to the Complexity Matrix in Lecture 02, which of the following correctly classify **Backgammon**? *(Select all that apply)*
* A) Fully Observable
* B) Multi-Agent
* C) Stochastic
* D) Static
* E) Continuous

**Correct Answers:** **A, B, C, D**  
**Explanation (සිංහලෙන්):**
* A, B, C, D නිවැරදිය: Backgammon වල සියලු කොටු පෙනේ (Fully Observable), ක්‍රීඩකයන් දෙදෙනෙකි (Multi-Agent), කැට පෙරළීම නිසා අහඹුය (Stochastic), ක්‍රීඩකයා සිතන අතරතුර ලෑල්ල වෙනස් නොවේ (Static), සහ කොටු ගණන සීමිතය (Discrete).
* E වැරදිය: එය Continuous නොවේ, Discrete වේ.

---

#### Question 40
Which of the following architectural agent types were highlighted as upcoming topics in Lecture 03? *(Select all that apply)*
* A) Simple Reflex Agents (condition-action rules)
* B) Model-Based Reflex Agents (internal state memory)
* C) Goal-Based Agents (planning and projection)
* D) Utility-Based Agents (balancing trade-offs)
* E) Quantum Superposition Agents (multiverse execution)

**Correct Answers:** **A, B, C, D**  
**Explanation (සිංහලෙන්):**
* A, B, C, D නිවැරදිය: Lecture 02 අවසානයේ Lecture 03 සඳහා හඳුන්වා දුන් ප්‍රධාන agent වර්ග 5 වන්නේ Simple Reflex, Model-Based, Goal-Based, Utility-Based, සහ Learning Agents වේ.
* E වැරදිය: එවැනි agent වර්ගයක් දේශන සටහනේ සඳහන් නොවේ.

---
