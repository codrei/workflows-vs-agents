# Workflows vs agents: when a fixed pipeline beats a free-running agent

Marco Andrei R. Belen · December 2026

My rule is simple. If I can write the steps down before the work starts, I build a workflow. I only reach for an agent when the next step depends on what the last step found, and even then I put limits around it.

By workflow I mean code that decides the steps and their order. A model can do one small job inside a step, like reading a scan or writing a sentence, but it never decides what happens next. By agent I mean the model decides the next step itself, in a loop: it picks a tool, looks at the result and chooses again until it thinks it is finished.

A workflow is cheaper, faster and easier to test, and I can explain every result. An agent can handle surprises, but every extra step it takes is another place to go wrong. So I ask three things. Are the steps the same every time? What does a mistake cost? Does someone need to trace the result later? Same steps, costly mistakes and a paper trail all point to a workflow.

## Example 1: A daily trends digest

My choice: a workflow with one model step.

This is my Quest 2 project, and it is the example I trust most because I ran it. Every day the same thing happens: read five news feeds, pick the five best stories, write a post idea for each. My code fetches the feeds and sends them to Gemini. Then my code checks the answer. It accepts only story numbers that exist and it copies each title and link itself, so the model cannot invent a link. The reliable part of the project is that checking, not the model.

My first real run crashed. Gemini took longer than 60 seconds and my script did not handle the timeout. I added a retry and a test for it. A workflow gives that kind of problem a place to live: one fixed step, one known failure, one fix. A free-running agent would add cost, delay and the risk of a made-up source, and it would gain nothing, because the steps never change.

An open question like "why is our competitor's launch trending?" is different. It has no fixed steps, so that would be agent work.

## Example 2: Entering invoices and receipts

My choice: a workflow, with a person checking the unclear lines.

At my student assistant job I typed the supplier, date and total from invoices and receipts into Excel. The steps were the same every time. The hardest part was the item descriptions. Sometimes two lines had the same description, like "pen", but they were not the same item, because one was another brand. The text alone could not tell me that.

So I would build it as a workflow. Code reads the fields, checks that the numbers add up and saves the record. Any line whose description matches another line in the same document goes to a person, because a program cannot know whether two pens are the same pen. A model could help read messy scans, but I would not let it decide that. An accountant has to be able to trace every number, and a free-running agent cannot promise that.

## Example 3: Complaints at an online shop

My choice: a workflow for the common cases, a limited agent for the rest, and a person for money.

Most complaints are the same few: late delivery, wrong item, damaged item. A workflow handles those with fixed rules. It looks up the order, checks the policy and sends the reply. The odd cases are different. A parcel delivered to the wrong building, a customer charged twice, an order record that is missing. The steps depend on what is found, so an agent with a short list of tools makes sense: look up the order, check the courier status, draft a reply.

I would put three limits on it. A cap on the number of steps, tools that can only read, and a person who approves any refund before money moves.

## What my own builds showed

Two of my other builds showed the same thing. In my tool-use demo (Quest 1) the model only asks for a function and my code runs it. If it asks for one I never defined, it gets an error back instead of crashing the script, and the loop stops after 5 rounds so it cannot run forever.

In Agent Bobs, my team's project for the IBM Bob 2.0 Hackathon, three AI coding agents worked on one repository. One renamed a function and the other two wrote 84 lines that still called the old name. Git reported 0 conflicts, and the tests failed after the merge. With our server that flagged collisions, the same two agents were stopped before they wrote a line, and the tests passed. Every agent did its own job correctly. The damage happened between them, which is why free-running agents need rules around them.

So my recommendations are: the digest is a workflow with one model step, invoice entry is a workflow with a person checking unclear lines, and complaints are a workflow first with a limited agent for the odd cases and a person approving refunds.

*Drafted with AI assistance (Claude).*
