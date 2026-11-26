# 🇩🇪 Deutsch Quest

### Your personal AI-powered language-learning companion, built with n8n

Learning a language takes more than attending classes. It takes consistent practice, useful feedback, and revisiting what you've learned.

I attend German classes twice a week, but I wanted a way to keep practising between lessons.

So I built **Deutsch Quest**.

Every morning, Deutsch Quest sends me five personalized translation exercises through Telegram. It evaluates my answers, explains my mistakes, tracks my progress, and schedules grammar revision based on how I'm performing.

The goal is simple: **turn everyday moments, like my morning commute, into opportunities for meaningful learning.**

**Built with:** n8n · Telegram · Google Gemini · n8n Data Tables

## 📱 Deutsch Quest in Action

What does Deutsch Quest actually do?

Here's a typical learning session, from receiving my daily exercises to getting personalized feedback and tracking my progress.

### 1️⃣ Daily Practice — Learning That Fits My Routine

Every morning, n8n automatically selects a grammar skill from my German A2.2 curriculum and generates five translation exercises.

Two sentences focus on the selected grammar skill, while the remaining three provide mixed grammar practice.

The exercises arrive directly in Telegram, making it easy to practise during my morning commute or whenever I have a few minutes.

<img src="assets/screenshots/Daily_mission.png"
     alt="Deutsch Quest daily German translation mission delivered through Telegram"
     width="650">

### 2️⃣ Personalized AI Feedback — Understanding My Mistakes

After I submit my translations, Google Gemini evaluates the five sentences.

Instead of simply marking answers right or wrong, Deutsch Quest:

- ✅ Identifies grammatically correct answers.
- ❌ Explains mistakes in simple English.
- 📝 Provides corrected German sentences.
- 💪 Highlights what I did well.
- 🎯 Identifies grammar areas that need more practice.
- ✨ Offers a short motivational message.

Here's an example where I scored **3 out of 5**.

<img src="assets/screenshots/Personalized%20feedback.png"
     alt="Deutsch Quest personalized grammar feedback showing corrections and a score of 3 out of 5"
     width="650">

### 3️⃣ Learning Progress — Remembering What Matters

This is where n8n makes the difference.

My practice doesn't disappear after the conversation ends.

n8n stores my learning history in Data Tables and tracks:

- 📚 Grammar skills practised.
- 🔄 Previous attempts and mistakes.
- 📅 Dates for future grammar revision.
- 🔥 Consecutive days of practice.
- 🏆 Total practice days.

After completing my daily exercises, I receive a progress summary showing how consistently I've been practising.

<img src="assets/screenshots/Learning-streak.png"
     alt="Deutsch Quest Telegram progress summary showing learning streak and total practice days"
     width="450">

### 🔄 The Learning Loop

**Practise → Get Feedback → Remember Mistakes → Revise → Improve**

The AI helps generate and evaluate exercises, while n8n manages scheduling, integrations, persistent learning records, adaptive revision, and notifications.

**That's the real value of Deutsch Quest: turning occasional language practice into a consistent, personalized learning routine.**

---
## ⚙️ How Deutsch Quest Works — n8n Architecture

Deutsch Quest is built around two main n8n workflows.

### 🔹 DQ-04 — Daily Mission Generator

This workflow automatically creates and delivers personalized exercises.

| Step | n8n Component | What Happens |
|---|---|---|
| 1 | Schedule Trigger | Starts the workflow every morning at 08:00 |
| 2 | Data Table + Code | Checks existing missions and selects a grammar skill |
| 3 | Google Gemini | Generates five translation exercises |
| 4 | Validation Code | Checks that the generated exercises have the expected format |
| 5 | Data Table | Saves the new mission |
| 6 | Telegram | Sends the exercises to the learner |

### 🔹 DQ-01 — Answer Handler

This workflow evaluates answers and updates learning progress.

| Step | n8n Component | What Happens |
|---|---|---|
| 1 | Telegram Trigger | Receives the learner's translation |
| 2 | IF + Data Table | Verifies the learner and retrieves the active mission |
| 3 | Google Gemini | Evaluates the answers and explains mistakes |
| 4 | Data Table | Saves the evaluation results |
| 5 | Code + Data Table | Calculates the next grammar review date and updates progress |
| 6 | Telegram | Sends personalized feedback and the learning streak |

### 🧠 Persistent Learning Memory

Deutsch Quest uses two n8n Data Tables:

- **dq_missions:** Stores exercises, answers, feedback, and mission status.
- **dq_skills:** Tracks grammar skills, attempts, correct-answer streaks, and review dates.

This allows the automation to remember previous learning sessions and schedule future practice.

### 🔄 The Complete Learning Cycle

**Schedule → Generate Exercises → Telegram → Evaluate Answers → Save Progress → Schedule Revision**

The AI handles language generation and evaluation.

**n8n handles everything around it: scheduling, integrations, data persistence, conditional logic, and automation.**
## 📂 What's in this repository?

This repository contains **two sanitized n8n workflows**:

- [`DQ-01_Answer_Handler.json`](workflows/DQ-01_Answer_Handler.json) — Handles Telegram messages, evaluates translations, provides personalized grammar feedback, updates learning progress, calculates practice streaks, and supports `/start`, `/help`, `/progress`, and `/skip`.

- [`DQ-04_Daily_Mission_Generator.json`](workflows/DQ-04_Daily_Mission_Generator.json) — Automatically generates daily translation exercises, validates the five-sentence lesson, selects grammar skills for revision, saves missions, and delivers exercises through Telegram.

Together, these workflows create an automated learning loop that combines **daily practice, AI-powered feedback, persistent learning records, and adaptive grammar revision**.

The workflows are designed as a personal, single-learner implementation and can be adapted by other developers using their own n8n instance, Telegram bot, and AI credentials.

**The original source workflow exports were not modified.**

## Set up the workflows on your own n8n instance

1. Create your own Telegram bot and Telegram API credential in n8n.
2. Create your own Gemini API credential in n8n.
3. Create the two Data Tables described below and populate `dq_skills` with grammar skills to practise.
4. Import each JSON file from the n8n workflow editor's **three-dot menu → Import from File**.
5. Re-select the appropriate Data Table in **every** Data Table node. The old bindings were intentionally cleared.
6. Re-select Telegram credentials in the Telegram Trigger and Telegram send nodes; re-select Gemini credentials in each Gemini Chat Model node.
7. Replace **every** occurrence of `REPLACE_WITH_YOUR_TELEGRAM_CHAT_ID` with your own numeric Telegram chat ID. This includes the `Authorized Learner?` filter, Data Table filters, and Telegram Chat ID fields.
8. Check that your n8n instance/workflow timezone and the Schedule Trigger match the desired daily delivery time.
9. Test the Telegram answer-handling workflow with a sample OPEN mission before enabling automatic scheduling.
10. Test the mission generator once with no OPEN/PROCESSING mission, inspect the five English questions and five German reference answers, then publish the workflows when satisfied.

**Do not publish before configuring the placeholder and both tables.** Telegram chat identifiers should not be committed in the GitHub version you publish.

## Required n8n Data Tables

Create the following two n8n Data Tables (table names matter for understanding the workflow; after import, manually bind every Data Table node to your new tables).

### `dq_skills`

| Field | Type | Example |
| --- | --- | --- |
| `chat_id` | Text | Your own Telegram chat ID |
| `skill_key` | Text | `warten_auf` |
| `grammar_rule` | Text | `warten auf + Akkusativ` |
| `attempts` | Number | `0` |
| `streak` | Number | `0` |
| `due_date` | Text (ISO date) | Today's date, `YYYY-MM-DD` |
| `last_error` | Text | Empty |

Seed at least one row with a valid `chat_id`, `skill_key`, `grammar_rule`, and an appropriate `due_date`. For a realistic adaptive learning experience, add a curated list of German A2.2 grammar skills. Initialize all new skill attempt and streak counts to zero.

### `dq_missions`

Create these fields as Text: `mission_id`, `chat_id`, `skill_key`, `situation`, `instruction_en`, `reference_de`, `status`, `user_answer`, `is_correct`, `feedback_en`, `processing_token`, `processing_started_at`, `processing_alerted_at`, and `progress_checkpoint`.

Note: The implementation stores `is_correct` as a string representation (`"1"`/`"0"`), not as a boolean column. The workflow also uses the n8n-generated row `id`.

Initially leave the missions table empty; the generator creates an `OPEN` mission. Answer-handling uses `PROCESSING` and eventually `COMPLETED`; `/skip` may mark a mission `SKIPPED`.

## What makes it more than a chatbot?

The LLM generates grammar-appropriate exercises and assesses learners' answers, while n8n manages the scheduled trigger, user routing, persistent tables, state transitions, progress updates, and notifications. The next practice skill is chosen from saved review dates, not from free-form conversational memory.

## Important limitations

- These workflows currently assume **one authorized Telegram learner**. Sharing the bot URL with others does not automatically give them independent profiles or daily lessons.
- The adaptive skill tracking uses a simplified focus-skill score: in a five-sentence lesson, `is_correct` becomes true only if both focus sentences (1–2) are correct. The overall five-sentence score can differ from the value that advances the selected grammar skill's streak.
- The two workflow exports do not contain your live Data Table records or configured credentials.
- Other reliability and notification workflows may exist in the author's private n8n environment, but are **not included** in this two-workflow pack.
- AI output may occasionally be imperfect; keep a five-question validation check and inspect test missions before enabling the schedule.

## Before publishing your own fork

- Check all prompts, expressions and message templates for new hardcoded IDs or personal data.
- Do not include live execution data, screenshots of private chats, bot access tokens, or API keys.
- Verify the bot is not exposed to the public unless you have built per-user data isolation and appropriate resource limits.

Documentation: [n8n workflow export and import](https://docs.n8n.io/build/manage-workflows/export-and-import/) and [n8n Data Tables](https://docs.n8n.io/data/data-tables/).
