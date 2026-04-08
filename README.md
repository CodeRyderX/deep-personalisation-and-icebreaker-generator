# Deep Personalisation Icebreaker Generator

Generates short, human-sounding cold outreach icebreakers using real research.

## Results I've gotten

This has consistently gotten me over 4% response rates on my cold email campaigns (Industry standard is 1-3%)


## What it does

- Pulls leads from Google Sheets  
- Finds one strong, specific insight using Perplexity  
- Generates a natural icebreaker using Claude  
- Writes the result back to the sheet  

## Why it matters

Most outreach fails because it feels generic.

This system:
- Removes manual research  
- Scales personalisation  
- Improves reply rates  

## Example

Input:
- Name: Terry  
- Company: NLP Demystified  

Output:
"Hey Terry. Love your NLP Demystified podcast, helped me understand NLP properly. Thought it was worth reaching out"

## Stack

- n8n  
- Perplexity (research)  
- Claude (generation)  
- Google Sheets  

## How to use

1. Import `deep-personalisation-and-icebreaker-generator.json` into n8n  
2. Add API keys (Perplexity, Claude, Google Sheets)  
3. Run workflow  

## What this shows

- API integration  
- AI workflow design  
- Real-world automation  