---
layout: service-v3
permalink: /datayoga-transform/
title: "Low-Code Data Pipelines Framework"
seo_title: "DataYoga Transform: Open-Source Low-Code Data Pipeline Framework"
description: "DataYoga Transform is an open-source, low-code framework for building data and AI pipelines in simple YAML, for streaming data, batch processing and real-time integrations."

hero:
  eyebrow: "DataYoga Transform · Low-code data pipeline framework"
  heading: "Build data and AI pipelines with simple YAML."
  paragraphs:
    - "Define a pipeline in a YAML file and have it running in minutes. It works for streaming data, AI transformations, batch processing and real-time integrations."
  buttons:
    - name: "Get started on GitHub"
      link: "https://github.com/datayoga-io/datayoga"
    - name: "Read the documentation"
      link: "https://datayoga-io.github.io/datayoga/"

sections:
  - type: cols
    eyebrow: "Features"
    heading: "What DataYoga Transform does"
    items:
      - heading: "Stream processing"
        list:
          - "Connect to Kafka topics"
          - "Process message queues"
          - "Handle real-time data feeds"
      - heading: "Simple configuration"
        list:
          - "Define pipelines in YAML"
          - "No streaming code required"
          - "Built-in error handling"
      - heading: "Built-in integrations"
        list:
          - "Connect to databases directly"
          - "Process API data streams"
          - "Write to vector stores"

  - type: cols
    eyebrow: "Use cases"
    heading: "Common use cases"
    items:
      - heading: "Stream to AI vector store"
        text: "Transform streams into embeddings for real-time AI search and recommendations."
      - heading: "Event stream processing"
        text: "Process Kafka topics and message queues with simple YAML configuration."
      - heading: "Real-time data feeds"
        text: "Handle IoT sensors, logs and live data streams without complex code."
      - heading: "API integration"
        text: "Connect and transform API data streams automatically."

  - type: diagram
    eyebrow: "How it works"
    heading: "From any source to any target"
    text: "A YAML file lists the steps from source to target, and DataYoga Transform runs them."
    include: v3/diagrams/transform-flow.html

  - type: steps
    eyebrow: "Quickstart"
    heading: "Get started in minutes"
    text: "Run your first data pipeline with our built-in example."
    steps:
      - title: "Install DataYoga"
        subtitle: "Using the pip package manager"
        text: "Install the framework:"
        code: "pip install datayoga"
      - title: "Initialize a project"
        subtitle: "Create a sample project"
        text: "Create a new project with examples:"
        code: "datayoga init hello_world"
      - title: "Run the sample pipeline"
        subtitle: "See it in action"
        text: "Transform and display sample user data:"
        code: "datayoga run sample.hello"

  - type: cols
    eyebrow: "Runtime"
    heading: "Runtime features"
    items:
      - heading: "Processing features"
        list:
          - "Back-pressure handling"
          - "Automatic retries"
          - "Stream checkpointing"
          - "Rate limiting"
      - heading: "Integration support"
        list:
          - "Apache Kafka"
          - "RabbitMQ"
          - "AWS SQS"
          - "REST APIs"

  - type: code
    eyebrow: "Examples"
    heading: "Pipeline examples"
    text: "Three examples with different sources and targets."
    items:
      - title: "Kafka to vector DB"
        yaml: |
          source:
            type: kafka
            topic: user-content
          transform:
            type: embedding
            model: openai
          target:
            type: vectordb
            store: pinecone  # or milvus/weaviate/etc
            index: real-time-content
      - title: "API to queue"
        yaml: |
          source:
            type: rest-api
            endpoint: /events
          target:
            type: rabbitmq
      - title: "Log processing"
        yaml: |
          source:
            type: file
            pattern: "*.log"
          target:
            type: elasticsearch

  - type: stats
    eyebrow: "At a glance"
    heading: "Open source and easy to start"
    items:
      - metric: "Installation"
        value: "pip install datayoga"
      - metric: "License"
        value: "Open source"
      - metric: "Support"
        value: "Active community"

  - type: faq
    eyebrow: "FAQ"
    heading: "Frequently asked questions"
    questions:
      - question: "How is DataYoga Transform different from traditional ETL tools?"
        answer: "You define pipelines in YAML files, not in complex workflows or a proprietary interface. Pipelines are faster to build and easier to maintain, and you are not locked in to a vendor."
      - question: "Can I use DataYoga Transform alongside my existing data tools?"
        answer: "Yes. DataYoga Transform is designed to complement your existing stack. Use it for specific pipelines while keeping your current tools, or gradually migrate processes as needed."
      - question: "Can I use DataYoga Transform for AI/ML pipelines?"
        answer: "Yes. You can turn data streams into embeddings, connect to vector databases and feed real-time AI applications, with the same YAML configuration you use for any other pipeline."
      - question: "Do I need to be a Python expert to use DataYoga Transform?"
        answer: "No. DataYoga is written in Python, but you define pipelines in YAML, and standard pipelines need no Python code."
      - question: "How scalable is DataYoga Transform?"
        answer: "It runs simple one-off pipelines and production streaming workloads alike. Back-pressure handling and checkpointing are built in to keep processing reliable at scale."
      - question: "Can I extend DataYoga Transform's functionality?"
        answer: "Yes. The built-in blocks cover most needs, and for anything else you can write your own blocks; the pluggable architecture makes that straightforward."

  - type: links
    eyebrow: "Community"
    heading: "Join our community"
    text: "Report issues and read the documentation."
    links:
      - name: "GitHub Issues"
        url: "https://github.com/datayoga-io/datayoga/issues"
      - name: "Documentation"
        url: "https://datayoga-io.github.io/datayoga/"

cta:
  heading: "Ready to build your data and AI pipelines?"
  text: "Start building flexible pipelines in minutes with DataYoga Transform."
  buttons:
    - name: "Quickstart guide"
      link: "https://datayoga-io.github.io/datayoga/"
    - name: "View on GitHub"
      link: "https://github.com/datayoga-io/datayoga"
---
