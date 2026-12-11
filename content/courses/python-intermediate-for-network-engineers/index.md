---
title: "Python Intermediate for Network Engineers"
date: 2026-12-07
description: "From scripts that work to maintainable Python tooling that talks to your whole network."
weight: 35
level: Intermediate
duration: "2 days"
language: "Dutch or English"
groupSize: "Max 10 participants"
# One entry per date. Use `pretix` for a pretix event URL (shows live spots),
# or `url` for another sign-up page. Leave both out for "sign-up opens soon".
sessions: []
tags: [python, nornir, napalm, pydantic, network automation, training, course]
---

Your scripts work. Now you want them to keep working: readable, debuggable, validated, and running against many devices at once. Over two days you turn loose scripts into tooling you and your team can rely on.

## What you'll learn

Day 1: write maintainable Python

- Logging instead of `print`: levels, handlers and formats
- Debugging in VS Code, including attaching to a script that is already running
- Writing your own classes, and when to use dataclasses or Pydantic
- Validating your inventory and settings with Pydantic
- Context managers, so connections always get closed

Day 2: talk to the network

- REST APIs with authentication, pagination, error handling and retries
- Talking to Containerlab devices from Python
- Nornir: inventory, tasks and running against many devices in parallel
- NAPALM: vendor-neutral facts, config changes with a diff, and rollback

## How it works

- Hands-on: at least half of each day you are writing code
- Lab: virtual Nokia SR Linux devices in Containerlab and a local API, running on your own laptop
- Day 1 ends with a validated device inventory; on day 2 you use it to run Nornir and NAPALM against the lab: collect facts, push a change, see the diff and roll it back
- The last part of day 2 is play time: build your own tool, with help at hand

## Who it's for

Network engineers who already write Python scripts, or who followed [Python for Network Engineers](/courses/python-for-network-engineers/). You know variables, lists, dictionaries, loops and functions.

## Practical

- Bring a laptop with admin rights, so you can install VS Code and Docker. You get setup instructions a week before the course.
- No network equipment needed: the lab runs on your laptop, and you keep it afterwards.
- The course is taught in Dutch or English, depending on the group. The material is in English.
- You book and pay through the sign-up link of each date, and get an invoice with VAT, ready for your employer.

## After this course

You go home with a working Nornir and NAPALM setup built on your own validated inventory, and the habits that keep code maintainable: logging, a debugger and clear data models.

A good first step on Monday: take your most-used script, add logging and a Pydantic model for its input, and run it with Nornir against a few devices.
