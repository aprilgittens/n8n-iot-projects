# n8n IoT Projects

Workflows, Nod rules, agent skills, and build notes for connecting n8n to the physical world: smart lights, sensors, plugs, displays, and anything else that can take an API call.

Every project here comes with a blog post that explains the thinking behind it and a ready-to-import set of n8n workflows, so you can read the story, then build your own version.

## Start here

New to IoT automation in n8n? Read **[10 Essential Nodes for Automating the Physical World](https://blog.n8n.io/10-essential-nodes-for-automating-the-physical-world/?utm_source=github&utm_medium=referral&utm_campaign=2026_q4_glob_devrel-iot_content)** first. It covers the building blocks used throughout this repo, and each project below lists which of those nodes it puts to work.

## Projects

| Project | What it does | Hardware | Essential nodes used | Blog post | Video |
|---|---|---|---|---|---|
| [Focus Mode](projects/focus-mode/) | A Nod prompt starts a focus session; n8n classifies incoming email and turns on a Philips Hue bulb when something is urgent. | Philips Hue bulb + Bridge | Philips Hue, Wait | [Read](https://blog.n8n.io/the-ambient-inbox-building-an-intelligent-notification-system-with-nod-and-philips-hue/?utm_source=github&utm_medium=referral&utm_campaign=2026_q4_glob_devrel-iot_content) | [Coming Soon](https://www.youtube.com/@prettywiredbuilds) |


## How to use a project

1. **Read the blog post** linked in the table to understand what the project does and why.
2. **Open the project folder** and check its README for prerequisites, hardware, and credentials.
3. **Import the workflows** into n8n: open a new workflow, then **⋯ → Import → From file**, and select the `.json` file from the project's `workflows/` folder. Alternatively, copy and paste the content from the `.json` file to the canvas.
4. **Reconnect credentials.** Exported workflows don't include credentials, so you'll need to select or create your own for each node that asks for one.
5. **Recreate any data tables** using the schema in the project's `data-tables/` folder.
6. **Customize and test.** Every project README has a "Make it your own" section with ideas for adapting it.

## Repo structure

```
.
├── README.md                  ← you are here
└── projects/
    └── focus-mode/
        ├── README.md          ← setup guide for this project
        ├── workflows/         ← n8n workflow JSON exports
        ├── Nod-rules/         ← Nod rules (if the project uses one)
        ├── data-tables/       ← table schemas
        └── assets/            ← screenshots and diagrams
```

## Prerequisites

- An n8n instance (n8n Cloud or self-hosted)
- The hardware listed in each project's README
- Credentials for the services each project uses

## License

[MIT](LICENSE)
