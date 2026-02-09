# Passion-Authenticity-Ranker

A vector function that ranks YC applications by founder passion and authenticity, evaluating whether founders have burning need to solve their problem or are making a calculated bet on a market opportunity.

## Purpose

The passion-authenticity-ranker answers the most consequential question in evaluating startup founders: **Do these founders have a burning need to solve this problem, or are they making a calculated bet?**

This distinction matters because startups are brutal. The founders who persist through years of setbacks are usually those with genuine, visceral connection to the problem—not those who chose it intellectually because the market was large.

## Input

The function accepts an array of YC applications, each containing:

### Required Fields
- **founders**: Array of founders with name, background, and role
- **founder_video**: Video of founders introducing themselves and their idea
- **what_company_does**: Brief description of the company
- **why_pick_idea**: Why the founders chose to work on this specific idea

### Optional Fields
- **demo_video**: Video demonstration of the product
- **who_are_competitors**: Description of the competitive landscape
- **how_far_along**: Current progress and stage of development
- **what_company_will_make**: Description of what the company will build
- **are_people_using**: Whether people are currently using the product
- **do_have_revenue**: Whether the company has revenue
- **money**: Funding and financial information
- **prev_accelerator**: Previous accelerator participation
- **same_idea_reapply**: If reapplying with same idea, what has changed
- **other_ideas**: Other ideas the founders considered
- **category**: Business category or industry

## Output

Returns a probability distribution (array of numbers summing to ~1) where higher scores indicate founders with stronger burning need vs. calculated bet.

## Evaluation Dimensions

The function evaluates applications across 13 dimensions:

1. **First-Person Experience Depth**: Does the "why pick idea" contain first-person narratives with specific incidents?
2. **Solution Journey Evidence**: Have founders traveled through alternatives with scar tissue from real attempts?
3. **Time Investment Authenticity**: Has this problem occupied their minds for years, not weeks?
4. **Founder Background-Problem Alignment**: Do backgrounds reveal proximity to the problem?
5. **Video Emotional Authenticity**: Does the founder video show genuine passion vs. rehearsed performance?
6. **Customer Specificity**: Are customers described as real people or market abstractions?
7. **Language Authenticity**: Does the application use insider language or outsider framing?
8. **Motivation Sequencing**: Does pain or opportunity come first in the narrative?
9. **Buzzword Independence**: Does substance remain without trendy technology labels?
10. **Competitor Knowledge Depth**: Does competitor knowledge come from usage or research?
11. **Demo Video Problem Intimacy**: Does the product feel built by someone who lived the problem?
12. **Persistence Prediction**: Would these founders persist through years of setbacks?
13. **Holistic Passion-Authenticity Assessment**: Final gestalt evaluation

## Signals of Burning Need

- First-person narratives with specific incidents, named people, dated events
- Journey through incumbent solutions with specific failure moments
- Years of dormant obsession now being activated
- Genuine emotional engagement visible in video
- Customers described as real people with specific stories
- Domain-native vocabulary used naturally
- Problem and customer pain lead the narrative, market size secondary

## Warning Signs of Calculated Bets

- Third-person descriptions: "Users need...", "The market wants..."
- Generic competitor lists without personal experience
- Recently "discovered" opportunity
- Polished but hollow video delivery
- Customers as abstractions: "SMBs with 10-50 employees"
- Buzzword-heavy language
- Market opportunity leads: "This is a $50B market"

## Example Usage

```json
{
  "items": [
    {
      "founders": [
        {
          "name": "Sarah Chen",
          "background": "ER nurse for 10 years, saw patients struggle with discharge instructions",
          "role": "CEO"
        }
      ],
      "founder_video": {"type": "video_url", "video_url": {"url": "https://..."}},
      "what_company_does": "Personalized video explanations for discharge instructions",
      "why_pick_idea": "I spent 10 years watching patients nod along to instructions they didn't understand..."
    },
    {
      "founders": [
        {
          "name": "Jason Thompson",
          "background": "MBA, 3 years at McKinsey in healthcare practice",
          "role": "CEO"
        }
      ],
      "founder_video": {"type": "video_url", "video_url": {"url": "https://..."}},
      "what_company_does": "AI-powered patient engagement platform",
      "why_pick_idea": "Healthcare is a $4.3T market with significant inefficiencies..."
    }
  ]
}
```

The function would rank the first application higher due to stronger burning need signals.
