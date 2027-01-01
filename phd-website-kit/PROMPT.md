Build my academic research website in this folder. I am Md Soad Solaiman, and I will send it to professors for PhD applications. They have very little time, so they must understand my work within a minute of scrolling.

## Content
All text is already written in `content/`. Read every file before you start.
- `content/projects/`: one file per project, numbered in display order
- `content/publications.md`
- `content/career-skills-contact.md`

Use the numbers, names, dates and links exactly as written. Do not invent, round or add any result, skill, research interest or claim. If something is missing or looks wrong, tell me instead of filling it in.

## Home page: one scrollable page, in this order
1. **Header:** my name, "Master of Data Science · B.Sc. Industrial & Production Engineering", and a small sticky menu: Projects, Publications, Career, Skills, Contact. Keep it short so that the projects are visible almost immediately.
2. **Projects:** one card per file in `content/projects/`, in number order. Each card has:
   - the project title
   - the tools used
   - 3 to 5 short bullets with the key characteristics from that file. For machine learning projects: the task and data, the model, the activation function, the optimiser or training method, and the main result with its metric. Say whether a result is a test, validation or cross-validation score. For the statistics and business projects: the question, data, methods and main result.
   - a "View project" link to its own page

   Special cases:
   - Time series: show a clear "Work in progress" label on the card and on its page.
   - South Australia rental market: show only the heading, tools and links on the card. It has no project page.
   - Career Embassy: it comes last, labelled "Capstone project".
3. **Publications:** each paper with its authors (my name in bold), my role, award, tools, summary and links.
4. **Career:** Education, then Experience.
5. **Key skills:** short grouped lists.
6. **Contact:** email, mobile, LinkedIn, GitHub and a CV download button.

## Project pages
Each project except the rental market one gets its own page, showing the full content of its file: every heading, table, finding and link. Add a "Back to projects" link at the top and previous/next project links at the bottom.

## Design
- Simple, calm and academic: white background, dark text, one accent colour, a readable font and generous spacing. No stock images, animations, skill bars or decorative icons.
- Tables must be easy to read, and scroll sideways inside their own box on a phone.
- It must work well on phones and laptops, with a keyboard, and with good colour contrast.

## Technical
- Plain HTML, one shared CSS file and very little JavaScript. No framework and no build step, so I can open `index.html` directly and host it on GitHub Pages.
- Use relative links so that it works in a subfolder. Open external links in a new tab.
- Give each page a proper title and description.
- The CV button links to `assets/Md_Soad_Solaiman_CV.pdf`. I will add that file myself, so tell me if it is still missing at the end.

## Before you finish
- Compare every number and link on the pages with the files in `content/`.
- Check the home page and one project page at phone and laptop width, and fix anything that overflows.
- Check that every internal link works.
- Do not publish or push anything. Tell me how to open the site, and list anything I still need to do.
