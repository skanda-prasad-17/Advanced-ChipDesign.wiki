## **Routing & Design Rule Check (DRC)**  

### **Maze Routing and Lee’s Algorithm**  

Routing is the process of determining the **optimal path** to connect two circuit elements, such as **clocks, flip-flops, or logic gates**. Several routing strategies exist, including the **Steiner Tree Algorithm** and the **Line Search Algorithm**. One of the fundamental routing techniques is **Maze Routing**, specifically **Lee’s Algorithm (Lee, 1961)**.  

Consider a scenario where two points, **1 (source) and 2 (target), need to be connected**. The goal is to determine the **shortest and most efficient** path, avoiding excessive bends or zig-zags, while favoring **L-shaped connections**. From an algorithmic perspective, the software needs to explore and determine this route, whereas from a **physical design standpoint**, this path represents the actual **metal wire** that facilitates signal transmission.  

Lee’s Algorithm is widely utilized in **grid-based routing**, making it well-suited for **integrated circuit (IC) design**. It systematically finds a path in a **maze-like grid** using a wave-expansion method.  

### **Steps in Lee’s Algorithm**  

1️⃣ **Initialization:**  
- The algorithm begins by setting up a **routing grid or matrix** over the routing area.  
- Each grid cell is classified as one of the following:  
   **Obstacle** (blocked areas like macros, hard IPs).  
   **Empty space** (available for routing).  
   **Visited cell** (explored during wave propagation).  
   **Source (S)** (starting point).  
   **Target (T)** (destination to be reached).  

2️⃣ **Wave Expansion:**  
- The algorithm starts at the **source cell (S)** and expands outward in all directions.  
- Neighboring cells (**up, down, left, and right**) are examined, and each **newly visited** cell is assigned a value **one greater than the lowest neighboring cell** (excluding obstacles).  
- This expansion continues until it **reaches the target (T)** or **no further movement is possible**.  

3️⃣ **Backtracking & Path Reconstruction:**  
- Once the **target is reached**, the algorithm traces back through the **cell values** to reconstruct the shortest route to the **source**.  
- If multiple paths exist, the algorithm selects the one with **the fewest bends** for an optimized connection.  
- The final path follows a **non-diagonal approach**, ensuring it does not **overlap any obstacles** such as macros or HIPs.  

---

## **Design Rule Check (DRC) & Its Importance in Routing**  

Routing is not simply about connecting two points—it must also **adhere to specific design rules** to ensure manufacturability and reliability.  

For example, certain rules specify:  
 **Minimum wire spacing** between two adjacent interconnects.  
 **Minimum wire width and pitch** for different metal layers.  
 **Via placement constraints**, such as **via width, via spacing, and metal layer hierarchy** (higher metal layers should be wider than lower layers).  

**Why is DRC Important?**  
- Ensures the **design can be fabricated correctly** on silicon.  
- Prevents critical errors such as **signal shorts**, which can cause functional failures.  
- If a **signal short** is detected, the route can be adjusted by **moving it to a different metal layer**, though this can introduce additional DRC challenges.  

---

## **Routing in VLSI: Two Key Phases**  

In the **VLSI design flow**, routing is a **critical stage** handled by either **open-source** or **commercial** tools. The routing process is divided into two main phases:  

1️⃣ **Global Routing (Fast Routing)**  
- Uses high-speed algorithms to divide the **chip area** into **tiles or rectangles**.  
- Provides an **initial routing framework** to guide detailed routing.  

2️⃣ **Detailed Routing**  
- Fine-tunes the routing paths, ensuring **proper connectivity** and **compliance with DRC constraints**.  
- Uses **precise tracking techniques** to resolve congestion, timing violations, and layer assignment issues.  

---

## **TritonRoute & Its Features**  

TritonRoute is an **open-source detailed router** used in **VLSI design**. It incorporates several techniques to optimize routing and ensure compliance with **design constraints**.  

### **Feature 1: Pre-Processed Route Guides**  
- Routing **direction preferences** exist for different metal layers.  
  - **Metal 1 (M1)** prefers **vertical routing**.  
  - **Metal 2 (M2)** prefers **horizontal routing**.  
- When a **non-preferred direction route** is detected, the tool **splits the route into smaller segments** (unit-width paths).  
- **Preferred-direction segments** are then **combined**, and segments parallel to the preferred direction are **bridged using an upper layer**.  

### **Panel-Based Routing Approach**  
- The routing area is divided into **panels** (indicated by dashed lines).  
- **Even-indexed panels** are routed first, followed by **odd-indexed panels**.  
- This approach ensures **intra-layer routing remains structured**, progressing **layer-by-layer** from lower to higher metal layers.  

### **MILP-Based Optimization (Mixed Integer Linear Programming)**  
- The goal is to **minimize routing cost** while maintaining **efficient connectivity**.  
- The algorithm determines the **optimal path** between two **Access Point Clusters (APCs)**.  
- A **minimum spanning tree** is generated based on **cost evaluation**, ensuring the **most efficient routing solution** is selected.  

---

## **Key Takeaways**  

**Routing determines the best path** to connect components, with Lee’s Algorithm being a popular method for **maze-based routing**.  
**Design Rule Check (DRC) ensures manufacturability**, enforcing constraints like **minimum spacing, width, and via rules**.  
**VLSI Routing is divided into two key stages**: **Global Routing (framework setup) and Detailed Routing (final optimization & DRC compliance)**.  
**TritonRoute follows a structured routing methodology**, utilizing **pre-processed guides, preferred routing directions, and MILP-based optimization**.  
