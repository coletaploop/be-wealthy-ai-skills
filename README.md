# Be Wealthy AI skills

Skills for members of the Be Wealthy AI program. Each folder is one skill. You install it once, then your AI can run it any time you ask.

## How to install a skill

Open Claude in VS Code, in the folder we set up on your call. Paste this in, with the link to the skill's folder:

```
Install the skill from this page into this folder: <link to the skill's folder>

Read it first and tell me in plain words what it does. Then wait for me to say go.
```

Your AI downloads the folder into `.claude/skills` in your project. You do not need a GitHub account. If the skill does not show up when you type `/`, type `/reload-skills`. If it still does not show, close VS Code and open it again.

## Skills

| Skill | What it does |
|---|---|
| [website-checkup](website-checkup/) | Checks your website and Google listing and gives you a list of fixes, biggest first. If you want, your AI then helps you get more Google reviews, fix the site, or build a new one and put it live. |
| [january-pipeline](january-pipeline/) | Searches your email for "after the holidays": people who asked you to wait, and things you promised. Saves a January note to each person as a draft. You send them. |
| [Call Coach](call-coach/) | Review your own sales call or coach your team. Get feedback tied to a specific moment, a suggested question and a practice exercise for your team. |

## Good to know

- Every skill here only reads until you say yes. Nothing is published, bought, sent or changed without your OK.
- Keys and passwords go in your private keys file (`.env`). Never paste one into a chat.
- A skill is a plain text file. Open it and read it any time. Ask your AI to change it to fit your business.
