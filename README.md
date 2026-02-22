# Statistical Experiment Design Agent

An AI-powered conversational agent that automates A/B test design and sample size calculations.

## Problem
At Expedia Group, designing experiments requires statistical expertise, creating bottlenecks for product teams wanting to run A/B tests.

## Solution
A conversational AI agent that acts as a virtual experiment design consultant, guiding users through the design process and performing statistical calculations.

## Features
- Sample size calculation for proportion and continuous metrics
- Statistical power analysis
- Test duration estimation
- Natural language interaction
- Input validation and error handling

## Technical Architecture
- **Agent Framework**: Claude API with tool calling
- **Backend**: Python/Flask
- **Tools**: Statistical calculations using scipy
- **Deployment**: Replit (development), planning AWS migration

## Demo

## Usage Example
```
User: I want to test if changing our booking button color increases conversions
Agent: I can help you design that experiment! A few questions:
       1. What's your current conversion rate?
       2. How much daily traffic do you get?
       3. What size improvement would be meaningful to detect?
User: Our conversion rate is 4.5%, we get 50,000 visitors daily, 
      And we'd want to detect at least a 5% relative improvement.
Agent: [Calls sample size calculator]
       Based on your parameters, you'll need approximately 308,000 
       visitors per variant. With 50,000 daily visitors, your test 
       would take about 12 days...
```

## Validation
Tested on 2+ real experiment scenarios from Expedia hotel search and booking optimization projects.

## Next Steps
- Add sequential testing support
- Build React frontend
- Implement experiment plan templates
- Add collaboration features
