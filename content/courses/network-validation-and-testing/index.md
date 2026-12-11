---
title: "Network Validation and Testing without Equipment"
date: 2026-12-07
description: "Prove a network change is safe before it touches the network, using pytest, Batfish, SuzieQ and simulated devices."
weight: 36
level: Intermediate
duration: "1 day"
language: "Dutch or English"
groupSize: "Max 10 participants"
# One entry per date. Use `pretix` for a pretix event URL (shows live spots),
# or `url` for another sign-up page. Leave both out for "sign-up opens soon".
sessions: []
tags: [pytest, batfish, suzieq, testing, validation, network automation, training, course]
---

"Is this change safe?" is the question behind every maintenance window. In this course you learn to answer it with tests instead of hope, without needing a single real device.

## What you'll learn

- pytest for network automation: tests, fixtures and parametrize
- Testing your scripts against simulated devices with Mock'it, including slow and busy devices
- Batfish: analyse configs offline and catch broken BGP sessions and ACL mistakes before you deploy
- SuzieQ: treat network state as data, and assert on it before and after a change
- Combining it all into one test suite that tells you whether a change is safe

## How it works

- Hands-on: at least half of the day you are writing and running tests
- Fully offline lab: simulated devices, config snapshots and recorded network state, all running on your own laptop
- Every block builds toward one goal: a test suite that fails on a bad change and passes once you fix it

## Who it's for

Network engineers who already write Python scripts, or who followed [Python for Network Engineers](/courses/python-for-network-engineers/), and want to test changes before they go live. Basic git knowledge helps.

## Practical

- Bring a laptop with admin rights, so you can install VS Code and Docker. You get setup instructions a week before the course.
- No network equipment needed: everything runs offline on your laptop, and you keep it afterwards.
- The course is taught in Dutch or English, depending on the group. The material is in English.
- You book and pay through the sign-up link of each date, and get an invoice with VAT, ready for your employer.

## After this course

You go home with a working test suite and know which tool answers which question: pytest for your code, Batfish for your configs, SuzieQ for your network state.

A good first step on Monday: load your own configs into Batfish and write one test for something you now check by hand after every change.
