---
name: find-guides
description: Use when the user asks for Intakra's own public guides or background reading on buying signals or hiring signals, for example "does Intakra have a guide on hiring signals?", "find Intakra's guide to buying signals", or "where can I read how Intakra thinks about hiring signals?". Finds the public guides for one of those two topics, with no Intakra account.
---

# Find Intakra guides

This skill uses one public tool, `find_intakra_guides`, to find Intakra's public guides. It covers two topics: buying signals and hiring signals. It reads no account data and changes nothing.

## When not to use this skill

- The user wants companies compared against what they sell: use `compare-target-accounts`.
- The user wants evidence they supply scored: use `buying-signal-scoring`.
- The user asks about their own tracked accounts or leads: use `daily-brief` or `prioritize-tracked-accounts`.
- The user asks a general sales question that needs no Intakra guide: answer it directly.

## If the Intakra tools are not available

Ask them to connect the Intakra connector in their Claude client and sign in when asked. This tool needs no sign-in once the connector is connected. Without it, do not describe a guide you have not read.

## Inputs to gather

Only the topic. The `topic` argument accepts exactly two values: buying signals or hiring signals. If the request fits neither, say that the guide search covers only those two topics and ask whether one of them helps.

## Workflow

1. Match the request to one of the two topics. If both fit, ask which one, or search each in turn.
2. Call `find_intakra_guides` with `topic` set to that topic.
3. List the guides the tool returns, each with its title, the link the tool returns and one line on what it covers.
4. Before you quote or summarize details from a guide, read the guide itself. If you have not read it, give only the title and link and say so.

## How to read the results

The result is a list of public guides. It says nothing about the user's accounts, and a guide describes general patterns, not evidence about a particular company. An empty list means no guide matched that topic.

## Output template

Intakra guides on <topic>

- <guide title>: <one line on what it covers>, <link the tool returned>

Read so far: <which guides you opened, or "none yet">

## Guardrails

- Give only guides and links the tool returned. Do not invent a title or a link.
- Do not present a guide's general advice as a finding about a specific company.
- Do not suggest other products or ask the user to create an account in order to read a guide.

## Worked example

A user asks whether Intakra has anything on reading job posts as a sign that a company is about to buy. That fits hiring signals, so you call `find_intakra_guides` with `topic` set to hiring signals. The tool returns two guides. You list both titles with their links and a line each, and note that you have not opened them yet. The user asks what the first one says about timing, so you read that guide first and then summarize the relevant part in a few sentences.
