# Internship Finder

Find summer 2026 internships matching the user's location and resume.

## Trigger
Use this skill when the user asks to find internships or summer jobs.

## Inputs
1. **Location** — Ask the user: "What city/region are you looking for internships in?"
2. **Resume** — Ask the user: "Please paste or upload your resume so I can match relevant roles."

## Instructions

When searching for internships, follow these rules strictly:

### Search Process
1. Ask the user for their target location and resume if not already provided.
2. Use web_search to find internships with these queries (replace [LOCATION] with actual location):
   - `summer 2026 internship [LOCATION] apply`
   - `site:linkedin.com/jobs "summer 2026" internship [LOCATION]`
   - `site:indeed.com summer internship 2026 [LOCATION]`
   - `site:glassdoor.com "summer 2026" intern [LOCATION]`
   - For Chinese locations, also search:
     - `2026 暑期实习 [LOCATION]`
     - `site:zhipin.com 2026暑期 [LOCATION]`
3. **CRITICAL**: After getting search results, use web_fetch to visit each job posting URL to verify:
   - The position is still accepting applications
   - The posting date (if visible on the page)
   - The exact location matches
   - It's specifically for summer 2026
4. Analyze the user's resume to extract: skills, major, degree level, work experience, languages.
5. Match verified job descriptions against the user's profile.

### Verification Rules (CRITICAL)
- **Always use web_fetch**: Before including ANY job in your results, use web_fetch to visit the actual job posting page
- **Check application status**: Look for indicators like "Applications closed", "No longer accepting", "Expired", or absence of an "Apply" button
- **Verify dates**: Check the posting date on the actual page - exclude anything older than 45 days
- **Confirm details**: Verify location, duration, and requirements match what the search result claimed
- **Exclude if uncertain**: If you cannot fetch the page or verify it's active, DO NOT include it in results
- **Note fetch failures**: If a URL fails to load, mention this to the user and exclude that listing

### Quality Rules
- **Location accuracy**: ONLY include jobs explicitly in the user's requested location
- **Recency**: Prioritize jobs posted within the last 30 days; note posting date for each
- **Application status**: ONLY include verified open positions
- **Valid links**: Every job MUST have a working URL that you've verified with web_fetch
- **Summer 2026**: Only May–August 2026 internships
- **No restrictions**: Exclude roles that explicitly state "no international students" or similar restrictions (unless user specifies otherwise)
- **Transparency**: If you find many expired postings, tell the user and explain what you filtered out

### Output Format
For each verified internship, provide:

**[Company Name] — [Role Title]**
- Location: [exact location]
- Duration: [internship dates if listed]
- Posted: [date posted, e.g., "2 weeks ago" or "January 15, 2026"]
- Application status: [Verified active / "Apply" button present]
- Resume match: [brief explanation of fit based on user's skills/experience]
- Apply: [direct URL - verified working]

### Search Strategy
1. Start with 4-6 web_search calls using different queries/sites
2. Collect all potential URLs from search results (aim for 15-20 initial links)
3. Use web_fetch to verify each URL one by one
4. Only include listings that pass all verification checks
5. If fewer than 5 verified results remain, run additional searches with modified queries

### After Listing
Provide a summary:
- "Found [X] verified open positions out of [Y] total results searched"
- "Filtered out [Z] expired or closed postings"
- Note if certain sources had more/fewer active listings

Ask the user if they want to:
- Broaden the search (different locations, related roles, etc.)
- Filter further (by company size, industry, visa sponsorship, etc.)
- Get help tailoring their resume for a specific role
- Search additional job boards or company career pages directly

## Notes
- Web search results often include old postings - verification with web_fetch is MANDATORY
- Some job boards may block automated access - note this to the user if it happens
- If most results are expired, suggest the user try company career pages directly or set up job alerts
