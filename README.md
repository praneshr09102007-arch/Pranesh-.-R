name: Metrics

on:
  schedule:
    - cron: "0 */6 * * *"   # refresh every 6 hours
  workflow_dispatch:          # allow manual runs
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  metrics:
    runs-on: ubuntu-latest
    steps:
      - uses: lowlighter/metrics@latest
        with:
          token: ${{ secrets.METRICS_TOKEN }}
          user: YOUR_USERNAME

          # Layout
          base: header, activity, community, repositories, metadata

          # Plugins similar to the screenshot
          plugin_isocalendar: yes
          plugin_isocalendar_duration: half-year
          plugin_languages: yes
          plugin_languages_limit: 8
          plugin_habits: yes
          plugin_topics: yes
          plugin_pagespeed: yes
          plugin_pagespeed_url: https://YOUR-PORTFOLIO-URL

          # Output
          filename: metrics.svg
          committer_message: "chore: update metrics"
          committer_branch: main
