# Task: turn my website into a professional academic research profile

You are redesigning the existing website in this folder. I am Md Soad Solaiman, applying for a PhD on AI in housing. The readers are professors who will give the page about 30 seconds. It should look like the profile page of a researcher at a good university: calm, precise, text-led and easy to scan. It should not look like a developer portfolio, a start-up landing page or a dashboard.

## 1. Before you change anything

1. Read index.html, all CSS, every page in projects/ and every file in content/.
2. Take a screenshot of the current home page at 1280px wide, so you can compare it later.
3. Copy the current site into a folder called backup/ so nothing is lost.
4. Tell me your plan in a few lines, then carry on without waiting for me.

Keep plain HTML and one shared CSS file, with relative links and no framework or build step. Do not publish, commit or push anything.

## 2. Accuracy rules

- Take every number, name, date and link from content/ or from this file. Never invent, round or upgrade a claim.
- Label every model score as test, validation or cross-validation.
- Do not add skills, interests, awards, collaborators or quotes that I have not given you.
- If something is missing, leave it out and list it at the end.
- Use British/Australian spelling, except in the published paper titles, which stay as printed.

## 3. Page order

01 About Me
02 Research Interests
03 Publications
04 Selected Research Projects
05 Other Projects
06 Education & Research Experience
07 Technical Expertise
08 Contact

Slim sticky menu at the top: About, Research, Publications, Projects, Experience, Contact. White or #FAFAF8 background, thin bottom border, 15px text. When a menu link is clicked, the section heading must not hide behind the menu (use scroll-margin-top). On phones the menu scrolls sideways or wraps neatly.

## 4. Visual design

Colours
- Page background #FAFAF8, cards #FFFFFF
- Headings #172A46
- Body text #374151
- Links and accent #2456A6
- Borders #DDE1E7, table header background #F3F5F8

Type
- Headings: Source Serif 4, weight 600. Body: Inter, weight 400. Store both in assets/fonts, with Georgia and Arial as fallbacks.
- Name 38px, section headings 27px, project titles 22px, body 16px with line height 1.65, captions and tools 14px. On phones, name 30px and section headings 23px.
- Paragraphs no wider than about 75 characters.

Spacing
- Content width 1100px maximum, with 24px side padding, 16px on phones.
- 64px between sections, 40px on phones. Each section heading has a thin line under it.
- Use the same spacing steps everywhere: 8, 16, 24, 32, 64px.

Components
- Cards: 1px border, 6px corners, no shadow.
- Buttons: plain outlined, 1px accent border, 4px corners. Only Download CV is filled with the accent colour.
- Hover: a small change of border or link colour. Links in text are underlined on hover and always have a visible keyboard focus outline.

Never use shadows, gradients, coloured badges, icons, emoji, skill bars, counters, carousels, typing effects, scroll animations, dark hero banners or stock photos.

## 5. About Me
- Portrait top left, beside my name and introduction: assets/portrait.jpg, 140 x 140px, square with 8px corners, no border, filter or shadow. On phones it goes above the name. If the file is missing, hide the space and tell me.
- Name: Md Soad Solaiman
- Line below: Master of Data Science, Adelaide University · B.Sc. Industrial & Production Engineering, MIST
- Research statement: "I want to research how artificial intelligence can support fairer and more affordable housing. My study of South Australian rents showed how quickly affordability has changed for students. I bring experience in deep learning, time-series forecasting and statistical modelling, with a focus on testing models carefully and reporting where they fail."
- Buttons: Download CV (assets/Md_Soad_Solaiman_CV.pdf), GitHub, LinkedIn, Email.
- The portrait and text sit side by side on laptops, with the portrait on the left and its top level with my name. The whole section must fit on the first laptop screen, with Research Interests starting to show below it.
- Do not stretch or distort the portrait: use object-fit: cover.

## 6. Research Interests
Three short text items in a row, stacked on phones:
- AI for housing affordability: predicting rents and identifying where, and for whom, housing stress is growing.
- Forecasting housing markets: testing when time-series foundation models can be trusted over conventional methods.
- Trustworthy and fair models: clear uncertainty, explainable results and fair outcomes for renters.
These are interests, not completed work, so do not describe them as results.
Use plain text columns with a small heading each. No boxes or icons.

## 7. Publications
Use content/publications.md. List my first-author paper first. For each paper show the title, authors with my name in bold, conference name and year (2024), my role, a one-sentence summary, and Publication, PDF and DOI links. Add the GitHub link to the FlexSim paper only. Under the first paper, highlight in plain bold text: "First author · 2nd Place, IEOM Undergraduate Student Paper Competition (sponsored by Siemens)".
Show them as a clean list with a thin line between papers, not as cards. Order inside each entry: title, authors, conference and year, award or role, summary, links.

## 8. Selected Research Projects

This is the most important part. Earlier versions got it wrong by putting the tables and the figure side by side, which squeezed the tables. Every card must be ONE column, full width, in exactly this order:

1. Title
2. Topics, in italics
3. One-sentence summary
4. Technical table, full card width, two columns
5. Results table, full card width, centred, bold values, with a small caption
6. Figure, centred, at most 560px wide, with a caption
7. Key finding
8. Tools, in italics
9. Links: View Research → and GitHub ↗

Use this HTML for every card:

<article class="card project">
  <h3>Diabetes Prediction with a Neural Network</h3>
  <p class="topics">Deep Learning · Binary Classification · Healthcare</p>
  <p class="summary">Compared three MLP configurations for predicting diabetes from clinical measurements.</p>
  <div class="scroll">
    <table class="tech">
      <thead><tr><th scope="col">Technical component</th><th scope="col">Implementation</th></tr></thead>
      <tbody>
        <tr><th scope="row">Data</th><td>768 observations · 8 clinical features</td></tr>
        <tr><th scope="row">Architecture</th><td>MLP · 8 → 128 → 64 → 1 · ReLU · Sigmoid</td></tr>
        <tr><th scope="row">Optimisation</th><td>Weighted BCE · Adam · LR 0.0005 · Dropout 0.3</td></tr>
        <tr><th scope="row">Validation</th><td>Stratified 80/20 split · Early stopping · Separate test set</td></tr>
      </tbody>
    </table>
  </div>
  <div class="scroll">
    <table class="scores">
      <caption>Test set scores</caption>
      <thead><tr><th scope="col">ROC-AUC</th><th scope="col">Accuracy</th><th scope="col">Recall</th><th scope="col">F1-score</th></tr></thead>
      <tbody><tr><td><strong>0.843</strong></td><td><strong>72.6%</strong></td><td><strong>71.9%</strong></td><td><strong>0.661</strong></td></tr></tbody>
    </table>
  </div>
  <figure><img src="assets/figures/diabetes-roc-curve.png" alt="..."><figcaption>...</figcaption></figure>
  <p><strong>Key finding</strong> — The three configurations performed similarly (validation AUC 0.861–0.864), so a larger network added little.</p>
  <p class="tools">PyTorch · Scikit-learn · Pandas · NumPy · Matplotlib</p>
  <p class="links"><a href="projects/diabetes-classification.html">View Research →</a> <a href="...">GitHub ↗</a></p>
</article>

Card CSS rules: padding 32px (20px on phones), 28px between cards, tables width 100% with collapsed 1px borders, first column of the technical table 200px (110px on phones), cell padding 9px 14px. If the page has old rules such as .evidence or a card grid that place tables and figures side by side, delete them.

Show the five cards in this order, with exactly this content:

Card 1: ECG Heartbeat Classification
Topics: Machine Learning · Multi-class Classification · Healthcare
Summary: Compared Logistic Regression, Random Forest and a 1D CNN for classifying four heartbeat types on patients the models had not seen.
Data: MIT-BIH Arrhythmia Database · 48 recordings · 101,409 beats
Models: Random Forest (300 trees) · Logistic Regression · 1D CNN (ReLU, Softmax)
Training: Class weighting · CNN: Adam, LR 0.001, Dropout 0.3
Validation: Split by recording · 32 train / 8 validation / 8 test
Results (test set, Random Forest, macro-averaged): ROC-AUC 0.864 | Accuracy 89.2% | Recall 50.0% | F1-score 0.498
Key finding: The CNN reached 95.2% test accuracy but detected no supraventricular or fusion beats, so accuracy alone is misleading on imbalanced data.

Card 2: Blood Cell Image Classification
Topics: Deep Learning · Image Classification · Healthcare
Summary: Built a compact residual network from scratch to classify eight blood cell types, and compared it with a simple CNN and an MLP.
Data: 3,200 labelled microscopy images · 8 classes
Architecture: MiniResNet · 4 residual stages · ReLU · Softmax
Optimisation: Class-weighted cross-entropy · AdamW · LR 0.001 with cosine annealing
Validation: Random 80/20 split · 640 validation images
Results (validation set, macro-averaged): ROC-AUC 0.998 | Accuracy 96.9% | Recall 96.9% | F1-score 0.969
Key finding: MiniResNet reached 97.7% peak validation accuracy, against 88.1% for the simple CNN and 43.9% for the MLP.

Card 3: Diabetes Prediction with a Neural Network
Topics: Deep Learning · Binary Classification · Healthcare
Summary: Compared three MLP configurations for predicting diabetes from clinical measurements.
Data: 768 observations · 8 clinical features
Architecture: MLP · 8 → 128 → 64 → 1 · ReLU · Sigmoid
Optimisation: Weighted BCE · Adam · LR 0.0005 · Dropout 0.3
Validation: Stratified 80/20 split · Early stopping · Separate test set
Results (test set): ROC-AUC 0.843 | Accuracy 72.6% | Recall 71.9% | F1-score 0.661
Key finding: The three configurations performed similarly (validation AUC 0.861–0.864), so a larger network added little.

Card 4: Finding Home in South Australia
Topics: Public Data · Statistical Analysis · Housing Affordability
Summary: Studied where, and in what type of home, an international student can rent without housing stress.
Data: SA Government Private Rent Report · 2020–2025 · 12 regions
Method: Descriptive trend and regional comparison · Rent above 30% of income counts as stress
Outputs: Quarto report · Interactive Shiny calculator
Results (median weekly rent, South Australia): 2020: $345 | 2023: $479 | 2025: $550 | Change: +59.4%
Key finding: On an assumed income of $800 a week, no typical metro rental was affordable alone in 2025, but a three-bedroom home shared by three was affordable in all 12 regions.
Extra links: Full report, Calculator, Data source.
Its project page shows the full content of sa-rental-market-analytics.md. If that file is not in content/projects, stop and ask me for it.

Card 5: Trustworthy Time-Series Foundation Models
Show a plain text label: Work in progress
Topics: Foundation Models · Forecasting · Energy and Finance
Summary: Tests when zero-shot foundation models can be trusted over statistical and neural forecasting methods.
Data: South Australian electricity demand (230,784 half-hours) · Bitcoin daily prices (5,302 days)
Models: TimesFM 2.5 · Chronos-Bolt-Tiny · ARIMA family · Prophet · LSTM · Naive methods
Validation: Chronological splits · Diebold–Mariano tests
Results (test set, TimesFM): Electricity day-ahead: MAE 80.7 MW, 1st of 13 | Electricity 30-minute: MAE 16.4 MW, 1st of 13 | Bitcoin: MAE 1,349.9 USD, 6th of 10
Key finding: TimesFM cut day-ahead electricity error by 34.3% relative to SARIMA, but did not beat the naive forecast on Bitcoin.

Take the tools and GitHub link for each card from its content file.

Figures: keep the ones already in assets/figures if their numbers agree with the card. Otherwise use an existing figure from my public GitHub repository or report for that project. For blood cell, use a results chart, not cell images. Never draw or make up a figure. If none is suitable, leave it out and tell me.

## 9. Other Projects

A compact grid, two columns on laptops and one on phones, with equal-height cards. In this order:
- What Explains Student GPA?
- Building a Professional Netball Club with Data
- Handwritten Digit Classification and Clustering
- Butterfly Image Classification
- Employment Document Automation for Career Embassy, with the plain text label "Capstone project"

Each shows only the title, one sentence with the main result, tools and links. No tables or figures. These must look clearly less important than the featured projects.

## 10. Education & Research Experience

Two columns on laptops: dates on the left in a narrow column, details on the right. Use content/career-skills-contact.md. Education first, then Junior Research Assistant, then Assistant Engineer. Do not add other roles.

## 11. Technical Expertise

The skill groups from the same file as a simple two-column list: group name on the left, skills on the right. Plain text only.

## 12. Contact

Email, mobile, LinkedIn, GitHub and Download CV as a simple list. End with a small footer: © 2027 Md Soad Solaiman.

## 13. Project pages

- Same fonts, colours, menu and table style as the home page.
- "Back to projects" at the top, then title, subtitle and tools, then the full content of the project's file: every table, hyperparameter, finding and link.
- Previous and next project links at the bottom, following the home page order.
- Show "Work in progress" on the time series page.

## 14. Technical quality

- Correct heading order, a skip link, alt text on every image and text contrast of at least 4.5 to 1.
- A proper title and description on every page.
- External links open in a new tab with rel="noopener".
- Set image width and height so the page does not jump, and lazy-load images below the first screen.
- Add a print style, so a professor can print the page cleanly: no menu, and cards not split across pages where possible.

## 15. Check your work, then fix what you find

1. Take screenshots of the home page at 1280px and 390px, and of one project page at both sizes. Look at them yourself.
2. Confirm that every featured card is one column in the order given in section 8. If any table sits beside a figure, fix it.
3. Confirm that nothing overflows, and that wide tables scroll inside their own box.
4. Compare every number and link with content/ and this file.
5. Click through every internal link.
6. Compare with the first screenshot and ask: would a professor see my interests, my award-winning paper and my methods within 30 seconds? If not, tighten the spacing and text layout, but do not change the facts.

At the end, tell me in a short list: how to open the site, what you changed, and what I still need to supply, such as the portrait or CV.
