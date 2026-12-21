---
title: Z15001 webhook retries
---

# Z15001 webhook retries

Z15001-OUTSIDER-CANARY plain text from a GitHub user with no write access to this repository.

## Retry schedule

A failed delivery to `POST /z15001/webhooks` is retried after 1 minute, 5 minutes and 30 minutes.

## Response

The endpoint returns `202 Accepted` with the delivery `id`.
