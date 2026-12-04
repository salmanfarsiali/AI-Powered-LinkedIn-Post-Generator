# AI-Powered LinkedIn Post Generator

An AI-powered LinkedIn Post Generator built with **Python, LangChain, and OpenRouter**. This project makes LinkedIn content creation easier by automatically generating professional posts based on a user's topic and preferred language.

Instead of manually writing every post, users can simply enter a topic, choose a language, and let the AI agents handle the rest.

## Project Overview

The project uses a multi-agent workflow to generate LinkedIn posts.

A Router Agent first analyzes the given topic and classifies it into one of two categories:

- **Tech:** AI, Machine Learning, Programming, Data Science, Software, etc.
- **General:** Leadership, Education, Productivity, Career, Teamwork, etc.

Based on the classification, the system selects the appropriate writing agent and generates a LinkedIn post in the requested language.

## Features

- Accepts a topic and preferred language from the user.
- Automatically classifies topics as Tech or General.
- Uses a dedicated Tech Writer Agent for technology-related content.
- Uses a General Writer Agent for non-technical content.
- Implements conditional routing using LangChain's `RunnableBranch`.
- Generates professional and engaging LinkedIn posts.
- Supports multiple languages.
- Ends generated posts with a thoughtful question or call to action.

## Technologies Used

- Python
- LangChain
- LangChain OpenAI
- OpenRouter API
- Pydantic
- Google Colab / Jupyter Notebook

## Project Architecture

```text
AI-Powered-LinkedIn-Post-Generator/
│
├── Module_21_LinkedIn_Post_Generator.ipynb
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
└── demo_video_script.md
```

## Workflow Diagram

The following diagram shows how the AI agents work together:

```mermaid
flowchart TD
    A["User Input<br/>Topic + Preferred Language"] --> B["Router Agent"]
    B --> C{"Topic Classification"}
    
    C -->|"Tech"| D["Tech Writer Agent"]
    C -->|"General"| E["General Writer Agent"]
    
    D --> F["Generate LinkedIn Post"]
    E --> F
    
    F --> G["Final Output"]
    
    G --> H["Professional LinkedIn Post<br/>in Requested Language"]

    style A fill:#172554,color:#fff
    style B fill:#1e40af,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#16a34a,color:#fff
    style G fill:#0f766e,color:#fff
    style H fill:#334155,color:#fff
```

## How It Works

**1. User Input**

The user provides two inputs:
- Topic
- Preferred language

**2. Router Agent**

The Router Agent analyzes the topic and classifies it as either `tech` or `general`. It also provides a short reason for the classification.

**3. Conditional Routing**

LangChain's `RunnableBranch` checks the classification and forwards the request to the appropriate writer agent.

**4. Writer Agent**

The selected writer agent generates a LinkedIn post with:
- 2–4 short paragraphs
- Professional and engaging tone
- Relevant and meaningful insights
- A thoughtful question or CTA at the end
- The user's requested language

**5. Final Output**

The generated LinkedIn post is displayed to the user.

## Demonstrations

The project includes two required demonstrations.

### Demo 1: Tech Topic (English)

**Input:**
- Topic: `AI in Healthcare`
- Language: `English`

**Expected workflow:**

```text
AI in Healthcare
       ↓
Router Agent
       ↓
Tech Classification
       ↓
Tech Writer Agent
       ↓
English LinkedIn Post
```

### Demo 2: General Topic (Bengali)

**Input:**
- Topic: `Remote Work Productivity`
- Language: `Bengali`

**Expected workflow:**

```text
Remote Work Productivity
           ↓
     Router Agent
           ↓
   General Classification
           ↓
   General Writer Agent
           ↓
     Bengali LinkedIn Post
```

Both demonstrations show how the system automatically selects the appropriate writer based on the topic.

## Learning Outcomes

While working on this project, I gained practical experience with:

- Building AI-powered applications using LangChain.
- Designing reusable prompts for different AI agents.
- Implementing structured output with Pydantic.
- Creating conditional workflows using `RunnableBranch`.
- Connecting an LLM through the OpenRouter API.
- Understanding how multiple AI agents can collaborate within a workflow.

## Future Improvements

Some ideas I would like to explore in future versions:

- Add more topic categories and specialized writing agents.
- Support different LinkedIn writing styles.
- Add tone selection, such as formal, friendly, or storytelling.
- Generate relevant hashtags automatically.
- Build a simple web interface for easier use.

## Conclusion

This project helped me understand how multiple AI agents can work together to solve a practical problem.

By combining a Router Agent with specialized writing agents, I created a simple workflow that can classify topics and generate LinkedIn posts in different languages.

It was a valuable hands-on experience with LangChain, prompt engineering, structured output, and conditional routing. I'm looking forward to improving this project and exploring more possibilities in AI agent development.


*Developed as part of Module 21 – AI Agent Development.*
