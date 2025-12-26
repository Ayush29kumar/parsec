# Solving Complex Engineering Problems (GDS Form Inputs)

Use the following information to fill out the form "Solving Complex Engineering Problems Incorporating Sustainability Goals".

## 1. Mapping of Complex Engineering Problems with Washington Accord WPs

| WP Code | Description | Competencies (Check applicable) | Applicable? | Justification / Explanation |
| :--- | :--- | :--- | :--- | :--- |
| **WP1** | **In-Depth Engineering Knowledge** | Uses advanced algorithms, works with complex data structures, applies specialized domain knowledge. | **YES (High)** | Uses rsync hard-linking strategy and BTRFS subvolume management for efficient storage. Requires deep understanding of Linux filesystems and inode manipulation. |
| **WP2** | **Conflicting Technical & Non-Technical Issues** | Balances security with performance, evaluates resource limitations, considers user experience needs. | **YES (High)** | Balances the need for fast system recovery (RTO) with the constraint of limited local disk space. Optimizes for speed while ensuring data integrity. |
| **WP3** | **Abstract Thinking & Originality** | Designs new algorithms or models, creates original system designs. | **YES (Moderate)** | Designing a unified abstraction layer (Software Architecture) that can seamlessly switch between two fundamentally different key snapshot technologies (Rsync and BTRFS) without user intervention. |
| **WP4** | **Design and development of solutions** | Follows privacy rules, chooses scalable solutions, identifies risks. | **YES (High)** | Architecting a multi-threaded GTK3 application to handle long-running backup processes without freezing the UI. Includes error handling for critical filesystem operations. |
| **WP5** | **Use of modern tools** | Uses professional-grade tools, platforms, or emerging technologies. | **YES (High)** | Usage of **Vala** (modern GObject-based language), **Meson** build system, and **GTK3** widgets. Integration with systemd and D-Bus. |
| **WP6** | **The Engineer and The World** | Analyzes societal/environmental impact, safety, legal framework. | **YES (Moderate)** | Ensuring system stability and data integrity for end-users, protecting against data loss which can have significant personal or professional impact. |
| **WP7** | **Interdependence and multidisciplinary factors** | Integrates hardware/software, handles advanced constraints. | **YES (Moderate)** | Integrating system-level commands (storage/filesystems) with high-level GUI (Human-Computer Interaction). Bridging the gap between kernel-level features and user experience. |

## Conclusion
*   **Condition A (3 High)**: Met (WP1, WP2, WP4, WP5).
*   **Condition B (5 Mod/High)**: Met (All).
*   **Project Classification**: **Complex Engineering Project**.

---

## 2. Mapping of Project with SDG Goals

| SDG Goal Addressed | Target Description | Justification / Mapping Explanation | Expected Impact | Level |
| :--- | :--- | :--- | :--- | :--- |
| **SDG 9: Industry, Innovation, and Infrastructure** | Enhance scientific research and upgrade technological capabilities of industrial sectors. | The project leverages advanced filesystem technologies (BTRFS/Rsync) to create a robust infrastructure tool for Linux systems. It innovates by making complex recovery tools accessible to average users. | Improves reliability of digital infrastructure.Reduces downtime and maintenance costs. | High |
| **SDG 12: Responsible Consumption and Production** | Substantially reduce waste generation through prevention, reduction, recycling and reuse. | Promotes efficient storage usage through incremental snapshots and hard-links. Prevents data loss and the need for redundant hardware backups by optimizing local storage. | Reduced disk space consumption. Extended hardware lifespan due to efficient management. | Moderate |
