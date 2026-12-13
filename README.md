# Sumer Suman – Senior QA Engineer Portfolio

A static, responsive portfolio designed for GitHub Pages.

## Files
- `index.html` – main portfolio landing page
- `playwright-framework.html` – detailed Playwright + TypeScript project page
- `Sumer_Suman_Senior_QA_Resume.pdf` – downloadable resume

## Deploy / update on GitHub Pages
1. Extract this folder.
2. Upload the **contents** of this folder to the root of `sumersuman10.github.io` (not the containing folder).
3. Commit to the `main` branch.
4. Keep GitHub Pages configured to deploy from `main` and `/(root)`.
5. Wait for the Pages deployment to complete.

Live URL: https://sumersuman10.github.io/

## Add genuine project evidence
The landing page includes screenshot placeholders to avoid presenting fabricated screenshots or test results. Replace each placeholder with a screenshot captured from your actual work, for example:
- GitHub repository file tree showing the real framework structure.
- Playwright HTML report from a real test run.
- Trace Viewer or screenshot from a genuine failure investigation.
- Your GitHub profile/repository activity page.

Store image files in an `assets/` folder and replace the corresponding `.evidence-placeholder` block in `index.html` with an `<img>` element. Add descriptive alt text and optimize images before committing.

## Add LinkedIn recommendations
Only add real recommendations after obtaining permission from the author. Include the author's name, role/company (if they agree), and a link to the public recommendation where appropriate. Do not publish invented testimonials.

## Add measurable QA achievements
The current impact section uses facts documented in the supplied resume (5.5+ years, Aro.ai and Coursefinder.ai, and UI/API/DB validation). Add metrics only when you can verify them from reports or project records, such as:
- Number of automated tests and workflows covered.
- Regression execution time before/after automation.
- Defect leakage or escaped-defect trend over a defined period.
- Automation pass rate and stability over a meaningful sample.
- Release cycle time or manual effort saved.

Record the baseline, measurement window and calculation method so the numbers are defensible in an interview.

## Optional resume download analytics (GoatCounter)
Analytics is **not enabled by default**. The resume link has a `data-goatcounter-click="resume-download"` event attribute ready for GoatCounter.

To enable it:
1. Create your own GoatCounter site at https://www.goatcounter.com/ and choose a site code.
2. In `index.html`, find the commented GoatCounter script near the bottom.
3. Replace `YOUR-SITE` with your GoatCounter site code and uncomment the script tag.
4. Commit and redeploy. Resume download clicks will appear as the `resume-download` event in your GoatCounter dashboard.
5. Review the analytics provider's current privacy and cookie documentation and disclose analytics in a short privacy note if required for your use.

Do not add credentials, API keys or private tokens to this public repository. Analytics is optional and can be omitted entirely.

## Accuracy and privacy
- The AI case study distinguishes hands-on testing described in the resume from additional evaluation dimensions to build and evidence (such as formal hallucination checks and prompt consistency testing).
- Screenshot and testimonial areas are clearly marked until genuine materials are available.
- The mobile number is publicly displayed as requested. Consider that public exposure may lead to unsolicited calls or messages.
