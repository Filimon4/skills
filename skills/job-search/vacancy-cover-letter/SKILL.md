---
name: vacancy-cover-letter
description: Write a tailored cover letter by filling the user's TXT template with evidence from their latest PDF resume and a specific job posting. Check for missing template files and help the user add them. Accepts job postings as links, files, or pasted text.
---

# Cover Letter From a Template

Write a first-person cover letter ready to paste into a job application. Preserve the selected template's structure, tone, and signature. Tailor the fields marked for each vacancy.

## 1. Check the template files and read the inputs

- **Check on every invocation.** Resolve the `templates/` directory relative to the active `SKILL.md`. Check that the directory exists and that the required files are present, nonempty, and readable:
  - [Resume](templates/resume.pdf) (PDF)
  - [English cover-letter template](templates/cover-letter.en.txt)
  - [Russian cover-letter template](templates/cover-letter.ru.txt)
- **Missing files.** If the directory or any required file is missing, empty, or unreadable, tell the user which files need to be added or replaced. Give them the absolute path to the active skill's `templates/` directory and offer both ways to add them:
  - The user can create the directory if necessary and place the files there themselves.
  - The user can attach a PDF resume and TXT cover-letter templates, or provide the text of a cover-letter template for the assistant to save as a UTF-8 `.txt` file. When the user asks the assistant to add files, create the directory if necessary and save them under the filenames above. Ask for a PDF if the resume is supplied in another format. If write access is unavailable, tell the user and give them the destination path.
- Use the active skill's template directory. Do not silently substitute files from another installation or repository. Recheck the required files after they are added and request any that are still missing. Wait for the required files before drafting a letter.
- **Resume.** Extract the PDF text with an available tool. Use the resume and facts the user has explicitly confirmed as evidence about their experience. If the user supplies a newer PDF resume, use it and offer to replace the saved version.
- **Job posting.** Read the responsibilities, requirements, and application instructions. If a link is supplied, open it. If the description is inaccessible and the user has supplied no copy, ask them to paste it.
- **Template.** Use the TXT template selected by the user. Otherwise, choose the corresponding file above based on the requested language or, if unspecified, the language of the job posting. If the user supplies an updated template, use it and offer to replace the saved version.
- If evidence is missing for the main experience example, ask for the relevant resume excerpt or a concrete example. Reuse material already supplied.

## 2. Match the vacancy to verified experience

1. Identify the two or three most important requirements or responsibilities. Find the exact resume passage that supports each match. Use this mapping to choose what to highlight in the letter.
2. Pick one strong example of the candidate's individual contribution. Include the action and technical context, plus a result if it is documented. Keep the scale of the wider team or system distinct from the candidate's own responsibilities.
3. Select the relevant technologies supported by the resume. Use the employer's terminology where it accurately describes the candidate's experience.
4. If the template calls for a closing tied to the role, pick one concrete responsibility from the posting that the candidate's experience can support.
5. Check for any information explicitly requested in the cover letter. Include it when supplied. Ask a focused question if a required answer is missing. Base claims about skills, tenure, scope, and results on confirmed information.

## 3. Fill the template

Use the placeholders in the selected template. Common fields include:

| Placeholder | Content |
| --- | --- |
| `{{experience_example}}` | One concrete example of past work aligned with a key requirement. Match the surrounding subject, tense, and punctuation. |
| `{{relevant_technologies}}` | The relevant technologies confirmed by the resume. If none are supported, omit the sentence or clause that requires the list. |
| `{{optional_second_example}}` | A second example or documented result that addresses a different requirement. Omit the field when there is no useful example. |
| `{{team_goal}}` | A specific task from the job posting, phrased to fit the closing sentence. If the posting gives no suitable task, use a brief invitation to discuss how the candidate could contribute. |

Recognize other clear placeholders, such as `[ROLE]`. When omitting an optional field, clean up the surrounding grammar and whitespace. Follow the template's choices about greetings, introductions, language proficiency, and contact details.

## 4. Return the letter

Check that the company and role are correct wherever used, every claim has support, and no unresolved placeholders remain. Return only the completed letter, ready to copy. If the user supplied multiple vacancies, return one letter per vacancy and label each outside the letter text.

## Prompt sources

- Jobscan's targeted cover-letter prompt uses the job posting and resume as joint inputs. [Targeted Cover Letter Prompt](https://www.jobscan.co/blog/use-chatgpt-to-generate-a-cover-letter/#2-targeted-cover-letter-prompt)
- Teal's tailoring prompt maps job requirements to specific evidence from the resume. [Create a Job-Specific Tailoring Plan](https://www.tealhq.com/post/great-chatgpt-prompts-for-your-resume#21-create-a-job-specific-tailoring-plan)
