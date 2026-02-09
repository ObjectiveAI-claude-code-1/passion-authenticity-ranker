Create a vector function that ranks YC applications by authenticity and passion.

Input schema:
- type: object with 'items' array
- items: array of application objects (minItems: 2)
- Each application has: founders (array with name, background, role), founder_video (video), demo_video (video), what_company_does (string), what_company_will_make (string), why_pick_idea (string), who_are_competitors (string), money (string), how_far_along (string), are_people_using (boolean), do_have_revenue (boolean), prev_accelerator (string), same_idea_reapply (string), other_ideas (string), category (string)
- Required fields: founders, founder_video, what_company_does, why_pick_idea

Output: Probability distribution (array of numbers summing to ~1) where higher scores indicate founders with burning need vs calculated bet.

Evaluation criteria - Burning Need vs Calculated Bet:
1. Personal History with Problem: First-person narratives, specific incidents, emotional connection in 'why pick idea'.
2. Failed Attempts with Existing Solutions: Journey through alternatives, specific frustrations.
3. Time Investment: Long-term thinking, months/years not weeks.
4. Emotional Resonance: Genuine frustration, empathy, anger in video.

Warning signs of calculated bets:
- Generic problem descriptions anyone could write
- Absence of personal connection
- Buzzwords and trend-chasing
- Focus on market size before customer pain

Key question: 'Would they persist through years of setbacks because they genuinely care?'

Video signals: Genuine enthusiasm vs rehearsed talking points, specific customer stories with empathy.