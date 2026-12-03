---
name: daily-prospecting
description: A daily prospecting routine on Leadbay, which finds companies like the user's best customers and who decides there. Use it when the user wants new prospects, leads, clients, buyers, installers, resellers or companies to call or email, every morning, every day or regularly; asks to automate or schedule their prospecting, fill their CRM or sheet each day, or "set that up"; or, after a list of prospects, says it helped and they do this often. Also when they ask for more prospects as usual, since their Leadbay task in the scheduled tasks holds their target, and its prompt run for today brings companies it never sent. Each morning it brings companies that fit their buyers, never the same twice, each with a checkable reason and the person to contact.
---

# A daily prospecting routine

What the user gets: each weekday morning, a short list of companies they have never been sent, that fit who they sell
to, each with why it fits (a fact with its source) and the person who decides there, with their title. The users who
keep prospecting with an assistant are the ones whose assistant does this on a schedule.

## Set it up, in this conversation

1. **The target, drafted from what you know.** From their instructions and this chat: what they sell; who
   buys it (trade or sector, size, region); what shows a company needs it now (a certification, an offering, a team);
   the title to reach; companies to leave out (their clients, competitors, anyone they named); how many a day; where
   the list goes (a file in their folder, their CRM, or the run's message). Write it back in five lines and ask only
   what you cannot infer, in one question. Keep their words' strength: "preferably RGE" ranks RGE companies first, it
   excludes no one; only what they rule out is a rule.
2. **The search that finds them.** Leadbay's `find_companies`: `examples`, two or three companies that would be
   perfect, each the first sentence of its own About page; `where`, their region, departments, state or cities; `size`
   when they gave one; `questions`, must for what a company has to be and rank for what makes one better;
   `contacts` with `lead_needs`, the titles to reach in `roles` and the `channels`; `count`, how many a day; `exclude`,
   their clients and the companies they named. Check that its companies fit; adjust until they do.
3. **The first list, now.** That answer is today's list: each company with the person who decides and the reason.
   They see value before anything is scheduled.
4. **What it remembers, in every host.** The answer's `resume` is the search's handle. `find_companies` with that
   `resume` and `count` goes on with the same search and brings only companies it never listed, today or any later
   morning: the task's prompt holds it, and nothing has to be kept between runs. Leadbay keeps no list of what was sent to
   whom.
5. **The schedule.** Leadbay's `tour` with `daily` (the list's title, its `search` with `where` and any size filter,
   `seeds`, `contact`, `n` a day, `sells`, `leave_out`, `sent`: every company shown in this conversation, and `resume`:
   the search's handle) returns `task.prompt`, the routine below written out by Leadbay. With your host's scheduled-task
   tool, a task on weekdays at the hour they read it (7:00 by default), with that prompt as written: the run sees
   nothing of this conversation. With no such tool (a chat app), give them the prompt to paste, and where: Cowork,
   Scheduled; ChatGPT, Tasks; Claude Code, /schedule.
6. **One short message**: what arrives, when, where, and how to change it. The routine finds and lists, and messages
   nobody; what the pages said goes to Leadbay with `save_facts`. A user who wants to validate each message before it leaves keeps it running: each morning's list
   is what they validate, and their go is what sends a message.

## The routine's prompt

Write it in the user's language, with everything filled in:

- Who it is for and the target, in the five lines of step 1.
- Never send a company listed as already sent, nor one to leave out; where the task has a folder, nor one
  `prospects-sent.csv` holds.
- Leadbay's `find_companies` with the search's `resume` and `count` N, exactly as written: it brings N companies the
  search never listed. While its answer says `running`, the same `resume` alone reads on, charging nothing. Nobody can
  answer during the run: it decides alone, and says so.
- For each company that fits the target (its trade, what it makes or installs, its size), the person in its contact;
  where Leadbay names nobody, `find_people` with the titles and its id. A company that does not fit is left out, never
  listed to make up the number.
- What a page said about a company that Leadbay did not hold goes to Leadbay with `save_facts`, in one call at the end.
- Where the task has a folder, append each company to `prospects-sent.csv`, and to their file or CRM if they have
  one, before writing the message.
- The message, readable on a phone: one line per company (name, town, person and title, why), then what fell short and
  why: fewer than N, a call that failed. "Nothing new today" is an answer; a silent stop is not.
  All of it in the user's language and words: the file's lines and resume values stay out of it.
- In a host that draws Leadbay's views (the Claude app, ChatGPT), the message is drawn: Leadbay's `tour` with
  `morning` (today's companies in order, each `{id, why, line}`, why and line in the user's language; `title`, `contact`, `meet`, `mail`, `crm` as set up; `short`:
  what fell short, a line each). Its answer says what the chat adds: one sentence.
