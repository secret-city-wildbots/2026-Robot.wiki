# 🤖 Robot Architecture: Why It Matters

<details>
<summary>⚡ Why deciding on an architecture matters</summary>

Choosing a clear architecture **before coding** is essential for building maintainable, reliable, and reusable robot software. Key reasons include:

- **Faster Debugging** – When something breaks, you know exactly where to look  
- **Safer Changes** – You can tweak code without breaking the whole robot  
- **Easier Collaboration** – Multiple programmers can work on code without stepping on each other  
- **Reliability at Competitions** – A clean structure helps prevent last-minute competition disasters  
- **Readable Code** – Others can easily follow your code and understand what your robot does  
- **Reusable Code** – Good code can be brought back between seasons without needing a full rewrite

</details>

---

<details>
<summary>📁 Robot Architectures: Command-Based vs Timed-Based</summary>

### 🕒 1. Timed-Based Robot

**Description:**  
The robot runs periodic loops (`robotPeriodic()`) where all subsystems are updated each cycle. Actions are handled directly in these loops.

**Pros:**
- Simple to understand for beginners  
- Easy to implement small projects quickly  
- Minimal overhead – everything runs sequentially in one place  

**Cons:**
- Harder to scale for multiple subsystems  
- Harder to manage complex actions that need sequencing  
- Collaboration is tricky – changes in one part can break others  
- Less reusable – code often tightly couples functionality  

---

### 🛠️ 2. Command-Based Robot

**Description:**  
Uses a **modular, object-oriented approach**. Subsystems define robot hardware, and commands define actions. A scheduler runs commands, allowing them to run concurrently, sequentially, or conditionally.

**Pros:**
- Modular – easier to reuse code across seasons  
- Encourages clean separation of subsystems and actions  
- Easy to schedule complex behaviors (sequential or parallel)  
- Scales well for large teams and complex robots  
- Makes debugging easier since actions are isolated  

**Cons:**
- Steeper learning curve for beginners  
- Requires understanding of commands, subsystems, and the scheduler  
- More boilerplate code initially  

</details>

---

<details>
<summary>🏆 Robot Architecture Selection</summary> 

**Command-Based** is what we chose to go with for our project.

Please see the [Support Documents](https://github.com/secret-city-wildbots/2026-Robot/wiki#support-documents) for more detail on the Command-Based structure.

</details>

---

<details>
<summary>📁 Code Tree Structure</summary> 

Below is an example tree structure we should follow:

<img width="486" height="696" alt="image" src="https://github.com/user-attachments/assets/975ffdc5-13d4-40ae-9771-718c151c5190" />

</details>
