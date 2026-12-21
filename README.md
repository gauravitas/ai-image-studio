# ai-image-studio

**A written brief goes in. Finished, web-ready product and lifestyle photographs come out: camera-real, checked against the brand rules and the real product, with a record of every prompt, attempt and verdict.**

🛒 Running in production for **[Woodified](https://getwoodified.com)**, a store selling handmade wooden products, including carved custom portraits.
🎥 Walkthrough on Loom: https://www.loom.com/share/7ed2e123b46e4b84bb1681738e59e8d1

> This page is a showcase. The source code is private because it contains client work. Happy to walk through it live on a call.

---

## Why I built it

While building the Woodified website, I needed dozens of product and lifestyle images. Making them by hand in ChatGPT, even with a few automations, took a huge amount of time, and the results weren't accurate. I wanted to solve two problems:

1. **Stop spending my own time generating images** for every page I built.
2. **Stop rewriting prompts.** I wanted a system that remembers the product, the brand theme, the direction and the positioning, so every image comes out consistent without me starting from scratch.

Handmade products make this harder. Wood grain, carving and small details get smoothed out or invented, and a product image that doesn't match the real item is worse than no image at all. So the studio is built around one rule: **generative AI makes the room and the people, and the real product is never invented.**

## Examples from the live store

All of these are live on [getwoodified.com](https://getwoodified.com). The rooms and people are generated. The carved portraits are built from a stencil and placed in code, so the product matches what the workshop actually makes.

**Occasion banners: same product, same brand look, a different story each time**

<table>
  <tr>
    <td width="50%"><img src="assets/wedding.jpg" alt="Carved wedding portrait at a festive doorway"><br><sub>Wedding</sub></td>
    <td width="50%"><img src="assets/haldi.jpg" alt="Carved portrait at a haldi celebration"><br><sub>Haldi</sub></td>
  </tr>
  <tr>
    <td><img src="assets/partner.jpg" alt="Couple beside their carved portrait"><br><sub>For a partner</sub></td>
    <td><img src="assets/parents.jpg" alt="Parents beside their carved portrait"><br><sub>For parents</sub></td>
  </tr>
</table>

![Family unwrapping a carved portrait](assets/our-story.jpg)
<sub>Brand story banner</sub>

**Product page pictures**

![Product page pictures generated for Woodified](assets/lifestyle-examples.jpg)

**Portrait chain: source photo in, carved piece out**

<table>
  <tr>
    <td width="50%"><img src="assets/portrait-before.jpg" alt="Source photo of a couple"></td>
    <td width="50%"><img src="assets/portrait-after.jpg" alt="The same couple as a carved, backlit wooden portrait"></td>
  </tr>
  <tr>
    <td align="center"><b>Before:</b> source photo</td>
    <td align="center"><b>After:</b> stencil-built carved piece, backlit</td>
  </tr>
</table>

**Designer piece in generated rooms**

<table>
  <tr>
    <td width="62%"><img src="assets/horse-room.jpg" alt="Backlit horse art piece on a wooden wall with a family"></td>
    <td width="38%"><img src="assets/horse-lit.jpg" alt="Horse art piece with a family"></td>
  </tr>
</table>

## How it works

![How it works](assets/how-it-works.png)

1. **Request.** Every picture starts as a request: what it's for, where it goes, pixel sizes, format, file-size limit and a scene plan. Claude Code writes it while building a page, or from a chat.
2. **Orchestrator (Claude Code).** Loads the rules in a fixed order (global checklist, the brand's direction, the product recipe, the picture type's process and checklist), picks the reference photos and writes a prompt that spells out light, camera and what each attached image is for.
3. **Generation.** An OpenAI image model makes 3 candidates per stage, passed the prompt word for word. A reviewer ranks them and picks one.
4. **Product placed in code, not generated.** Python scripts (Pillow, NumPy, OpenCV) find the board, compute the crop for the page slot, place the carved piece in the room's light, recolour wood to measured colour targets and add the backlit glow.
5. **Detail pass.** For pictures with people, faces are cropped, re-rendered at native size, merged back in code, and the exact product is pasted back from the original.
6. **Edits stay consistent.** A one-line fix resumes the same session so the picture doesn't drift.
7. **Finals.** Every requested size is exported, compressed to fit its limit, logged, and shown to the owner on a one-click review page with before/after sliders.
8. **Batch mode.** Several pictures run in parallel as separate headless Claude Code sessions. Each writes a result file (finals, gate verdicts, lessons, anything blocked), and the planning session merges them.

## Quality gates

Four gates: **setup** (scene plan, before anything is generated), **source person**, **stencil** (bold, cuttable, pure black and white) and **final**.

- The orchestrator checks first. Then an **independent reviewer** runs. It sees only the gate, the images, the request and approved examples, never the orchestrator's reasoning or earlier verdicts. Claude Sonnet runs the early gates and Claude Opus runs the final one.
- A **15-point camera-real checklist** at 100% zoom: hands, teeth, eyes and catchlights, skin, hair edges, symmetry, cloned poses, background people, stray text, one light direction, lens, resolution, the piece sitting in the light, and proportions.
- **What blocks output:** any fail on a hard rule, a camera-real score under 4/5, or 3 failed attempts at a step. The orchestrator can't overrule a fail. A blocked job stops and shows every attempt.
- **"Beside the approved pieces":** a new portrait is compared at the same size with two approved pieces of the same type. If it's weaker in line weight, detail or likeness, it fails.

## It learns from every correction

The reviewer reads a **lessons ledger** before every review, and the ledger outranks its own taste. Each owner correction becomes a dated, typed lesson:

| Lesson | Meaning |
| --- | --- |
| **Miss** | Reviewer passed it, owner rejected it. A hard rule from then on |
| **False alarm** | Reviewer failed it, owner said it was fine. Don't fail it again |
| **Preference** | Anything else the owner says about a picture |
| **Repeat fault** | Same generation mistake seen twice. Also fixed upstream in the prompt template or recipe |

Every job must record what it learnt for the next job. Woodified's ledger already holds **35+ lessons**. Engine rules change only from measured incidents, and every rule in a recipe cites its source and date.

## Brand guidelines and recipes

- Each brand has a **context file** (company, buyer, product truth) and a **direction file** (setting, light, people, colour, mood, and a "never" list). The direction is added to every prompt automatically.
- Each recurring product has a **recipe** written from work already done: the words people use for it, the mandatory references per step, and open questions for the owner.
- Two kinds of reference: **website photos** are the truth for colour and finish; **photos of real delivered work** are for construction only, never colour, light or customers' faces.

## Safe by design

These are built and **switched off on purpose**:

- **Publishing.** Store images can be replaced in place through the Shopify Admin API, but the tool is a dry run unless told to commit, batch jobs can't upload or publish anything, and nothing reaches the live store without the owner's explicit yes.
- **Web access in batch jobs.** A job running with nobody watching reads project material only.
- **Approval-before-generating mode and mid-job stops.** Available per project or per request; Woodified has a set direction, so it doesn't need them.

## In numbers

- **150+** jobs run for Woodified, across **9** picture types and **6** recipes
- **20** live store pictures re-rendered by the detail pass and approved by the owner as a set
- **About 70 seconds** per generation
- **7.5 to 22 minutes** of wall time per finished picture in batch mode, gates included

## What's next

- Automated outside research: competitor and trend scanning to feed new concepts.
- Performance feedback: store and ad results feeding back into the system, so it keeps what works and drops what doesn't.
- Video: the same request, gate and lesson system applied to short product videos.

## Stack

Claude Code (orchestrator skill, blind reviewer subagent, headless batch sessions) · Claude Sonnet and Opus as reviewers · OpenAI image generation · Python 3 with Pillow, NumPy and OpenCV · Node for Shopify Admin uploads · Markdown for every rule, recipe, request and log

## Related

- [ai-content-engine](https://github.com/gauravitas/ai-content-engine): the same approach applied to video ads and static ads.

Built and maintained by [Gaurav Sahu](https://github.com/gauravitas).
