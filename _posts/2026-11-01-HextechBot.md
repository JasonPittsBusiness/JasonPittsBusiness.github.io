---
layout: inner
position: right
title: 'Hextech Bot'
date: 2026-11-01 12:00:00
categories: development
tags: Python SQLite Docker pytest
featured_image: '/img/posts/HextechBot-1130x864.png'
project_link: 'https://github.com/JasonPittsBusiness/hextech-bot'
button_icon: 'github'
button_text: 'View on GitHub'
lead_text: "A Discord bot that looks up League of Legends ranks through the Riot Games REST API, running 24/7 in Docker on my home server. It stores players, ranks and rank history in SQLite with a 60-second cache, refreshes ranks every 20 minutes and posts a leaderboard of rank changes twice a day. A pytest suite covers its parsing, ranking and database logic, and GitHub Actions runs the tests on every push and pull request."
---
