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
2. Use WebSearch to search for internships using these queries (adapt location based on user input):
   - `site:linkedin.com/jobs summer 2026 internship [LOCATION]`
   - `site:indeed.com summer 2026 internship [LOCATION]`
   - `site:glassdoor.com summer 2026 internship [LOCATION]`
   - `summer 2026 internship [LOCATION] apply now`
   - For Chinese locations, also search:
     - `site:zhipin.com 2026 暑期实习 [LOCATION]`
     - `site:shixiseng.com 2026 暑期实习 [LOCATION]`
     - `2026 暑期实习 [LOCATION] 官网招聘`
3. Analyze the user's resume to extract: skills, major, degree level, work experience, languages.
4. Match the search results' job description against the user's profile.

### Strict Quality Rules
- **Location accuracy**: ONLY include jobs that explicitly match the user's requested location. Do NOT include other-city jobs unless the user says that's okay.
- **Recency**: ONLY include postings from the last 30 days. If you cannot verify the posting date, say so.
- **Application status**: ONLY include positions that are currently open for applications. Do not list closed or expired postings.
- **Valid links**: Every job listing MUST include a direct, working URL. Use the actual job posting URL from the search results — NEVER guess or construct URLs.
- **Summer 2026**: Only include internships for summer 2026 (roughly May–August 2026). Exclude other time periods.
- **Restrictions**: Do not include roles that says explictly no for international students
 
### Output Format
For each internship found, provide:

**[Company Name] — [Role Title]**
- Location: [exact location]
- Duration: [internship dates if listed]
- Posted: [approximate posting date]
- Resume match: [brief explanation of why this matches the user's background]
- Apply: [direct URL to the job posting]

### After Listing
- Summarize how many results were found and how well they match.
- Ask the user if they want to:
  - Filter further (by company size, industry, etc.)
  - Search additional sources
  - Get help tailoring their resume for a specific role
