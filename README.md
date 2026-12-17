# Social Desk

A small, free static web app for planning social content and manually tracking legitimate client service requests.

## Features

- Content planner for post ideas, platform, date, and notes
- Request tracker with client, service, scope, and editable status
- Overview counts and status breakdown
- Responsive layout; no libraries, backend, sign-in, or paid domain required

## Run locally

Open `index.html` in a modern browser. Data is stored in that browser's local storage on that device. It is not synced, backed up, or shared with other users.

## Free online hosting

This repository includes a GitHub Actions workflow to publish the static site to GitHub Pages at `https://amalmr089-blip.github.io/social-media-toolkit/`. In repository **Settings → Pages**, choose **GitHub Actions** as the build and deployment source if Pages is not already enabled. The workflow deploys on pushes to `main`.

## Limits

This static app does not publish posts to social platforms, connect to platform APIs, handle payments, provide accounts/multi-user access, or store data on a server. It is a planning and manual tracking tool, not an engagement-selling system. Anyone with access to the same browser profile can see its local data; avoid entering sensitive personal information.
