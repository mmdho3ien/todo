# Product Requirements Document (PRD)

**Project:** Gamified Personal Life Management App (Android)\
**App Language:** English\
**Architecture:** Android (Offline-First with Firebase Sync)\
**Repository / Version Control:** GitHub

---

## 1. Product Overview

This application is a personal Android life-management and productivity app designed to organize core areas of life—**Workouts, Projects, Studies, and Habits**—through an addictive, Duolingo-inspired gamification loop.

The core objective is to make daily consistency and personal growth feel like a game. Instead of relying on virtual currencies or shops, the app focuses heavily on **category-based achievements**, a **unified monthly ranking system**, a **dual-tier streak mechanic**, and an **interactive companion mascot** supported by live Android widgets and behavioral notifications.

---

## 2. Technical Requirements & Architecture

* **Platform:** Android (Native or Cross-Platform targeting Android, must support Android Home Screen Widgets and Local/Push Notifications).
* **Language:** English only.
* **Version Control & Hosting:** The project source code must be hosted, managed, and deployed/maintained via **GitHub**.
* **Design System Constraint:** **Strictly NO Material 3 (Material You).** The implementation must not use Material 3 components, styling, or design guidelines under any circumstances.
* **Backend & Sync:** Firebase (Firestore + Firebase Auth if needed for single-user cloud backup).
* **Offline-First Requirement:**
  * The app must be 100% functional without an internet connection.
  * All reads/writes (tasks, streaks, XP, achievements) must be stored locally first.
  * When the device reconnects to the internet, local changes must automatically synchronize with Firebase without data loss or conflict.

---

## 3. Core Functional Modules

### 3.1. Life Categories

All user activities are organized into four primary life areas:

1. **Workouts**
2. **Projects**
3. **Studies**
4. **Habits**

### 3.2. "Today" To-Do List & Task Management

A dedicated daily view ("Today") displaying all scheduled tasks and habits for the current day.

* **Task Creation & Editing:**
  * Title, optional notes, and assigned Life Category (Workouts, Projects, Studies, Habits).
  * **Due Date Selection:** Ability to schedule tasks for today or future dates.
  * **Subtasks:** Ability to break down a main task into multiple checkable subtasks.
  * **XP Value:** Tasks/habits grant XP upon completion (e.g., based on difficulty or task type).

---

## 4. Gamification Engine

### 4.1. Unified Monthly Rank System (Seasons)

* **Unified Progression:** There is a single global rank shared across all life categories, driven by total XP earned during the current season.
* **10 Named Ranks:** Ranks use distinct, progression-themed titles rather than standard metallic tiers (Bronze/Silver/Gold). *(Example placeholder progression: 1. Spark → 2. Seeker → 3. Challenger → 4. Vanguard → 5. Tactician → 6. Sentinel → 7. Ascendant → 8. Sovereign → 9. Legend → 10. Apex).*
* **Monthly Soft Reset:**
  * Each season lasts one calendar month.
  * At the start of a new month, the user's rank undergoes a **soft reset** (drops down proportionally rather than resetting to Rank 1). For example, finishing at Rank 9 resets the user to Rank 3 or Rank 4 for the new season.
* **Season History:**
  * A permanent log displaying past seasons and the final rank achieved in each.
  * A highlighted record of the user's **All-Time Highest Rank**.

### 4.2. Dual Streak System & Freeze Mechanics

To balance consistency on bad days with high performance on good days, the app tracks two parallel streaks:

* **Normal Streak:**
  * Designed with a low barrier to entry so it can be maintained even on difficult days (e.g., completing at least 1 task or habit in a day).
* **Super Streak:**
  * Designed for high-output days with a stricter criterion (e.g., completing all scheduled tasks for the day or hitting a daily XP threshold).
* **Streak Freeze & Overflow Boost:**
  * **Earning:** For every **7 consecutive days** of maintaining the streak, the user earns **1 Streak Freeze**.
  * **Capacity:** The Streak Freeze inventory has a maximum capacity of **3**.
  * **Auto-Protection:** If a day is missed, 1 Streak Freeze is automatically consumed to preserve the streak.
  * **Overflow Reward (2x XP):** If the user earns a Streak Freeze while the inventory is already full (3/3), the freeze is not stored; instead, the user is immediately granted a **24-hour 2x XP Boost**.

### 4.3. Achievement System (Primary Progression Metric)

Achievements serve as the primary measure of long-term mastery across the user's life.

* **Category-Specific Achievements:** Deep, multi-tiered achievement tracks for each of the four life areas (Workouts, Projects, Studies, Habits)—e.g., milestones for total completed sessions, consecutive category streaks, or completed projects with subtasks.
* **General & Streak Achievements:** Milestones tied to Normal Streaks, Super Streaks, Rank milestones, and consistency records.
* **Progress Tracking:** Each achievement clearly tracks current progress toward the next unlockable milestone.

---

## 5. Engagement & Retention (Duolingo-Style)

### 5.1. Companion Mascot (Behavioral Logic)

* An interactive companion character acts as a partner throughout the user's journey.
* **State-Driven Reactions:** The mascot's state/messages dynamically change based on user activity:
  * Celebrating task completions, rank-ups, and unlocked achievements.
  * Encouraging the user during the day.
  * Showing urgency/concern when a streak is at risk late in the day.
  * Reacting to Super Streaks and active 2x XP boosts.

### 5.2. Live Android Widget

* A dynamic Android home screen widget inspired by Duolingo.
* **Live Updates:** Reflects the current streak count (Normal & Super), the companion mascot's current mood/state, and immediate daily status (e.g., whether today's streak is secured or still at risk).
* Tapping the widget opens the app directly to the "Today" view.

### 5.3. Smart Notifications

* Local/scheduled behavioral notifications designed to drive daily retention:
  * Daily reminders to check the "Today" list.
  * Escalating evening alerts if the Normal Streak is about to expire.
  * Notifications when a 24-hour 2x XP boost is activated or about to expire.
  * Monthly season reset summaries and new season kickoffs.

---

## 6. High-Level Data Entities (Firebase / Local DB)

* **UserProfile:** `currentXP`, `currentRank`, `highestRankEver`, `normalStreak`, `superStreak`, `freezeCount (max 3)`, `doubleXpExpiresAt`, `lastActiveDate`.
* **Task:** `id`, `title`, `category`, `dueDate`, `isCompleted`, `xpValue`, `subtasks[]`, `createdAt`, `updatedAt`.
* **Achievement:** `id`, `category`, `title`, `targetValue`, `currentProgress`, `isUnlocked`, `unlockedAt`.
* **SeasonHistory:** `seasonId (YYYY-MM)`, `finalRank`, `totalXpEarned`.

---

## 7. Explicit Out-of-Scope Items & Constraints

* **No Virtual Economy:** No coins, gems, or in-app reward shops.
* **No Daily Quests:** Progression is driven by user tasks, streaks, ranks, and achievements—not random daily quests.
* **No Material 3:** Material 3 (Material You) design components and styling are strictly prohibited.
* **No UI/Design Specifications:** Visual design, color palettes, typography, and layout styling are intentionally omitted from this document.