# 🇩🇪 Deutsch Quest

### Your personal AI-powered language-learning companion, built with n8n

Learning a language takes more than attending classes. It takes consistent practice, useful feedback, and revisiting what you've learned.

I attend German classes twice a week, but I wanted a way to keep practising between lessons.

So I built **Deutsch Quest**.

Every morning, Deutsch Quest sends me five personalized translation exercises through Telegram. It evaluates my answers, explains my mistakes, tracks my progress, and schedules grammar revision based on how I'm performing.

The goal is simple: **turn everyday moments, like my morning commute, into opportunities for meaningful learning.**

**Built with:** n8n · Telegram · Google Gemini · n8n Data Tables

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
