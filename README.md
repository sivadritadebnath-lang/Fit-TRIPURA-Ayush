# BMI Calculator — GitHub Pages

A standalone, responsive BMI calculator built with HTML, CSS and vanilla JavaScript. No build step, package installation, API key or server is required.

## Included features

- Metric (cm/kg) and imperial (feet/inches/lb) inputs
- Adult BMI calculation and standard adult categories
- Healthy-weight reference range for the entered height
- Input validation and guidance for users under 20
- Responsive layout, print result, accessibility labels and health disclaimer
- GitHub Pages deployment workflow

## Deploy using GitHub Pages

1. Download and extract the ZIP file.
2. Sign in to GitHub and create a **new public repository** (for example, `bmi-calculator`). Do not initialise it with a README if you plan to upload these files as the first commit.
3. Open the new repository and choose **Add file → Upload files**.
4. Upload the *contents* of the extracted `bmi-calculator-github` folder, not the enclosing folder itself. The repository root must show `index.html`, `assets/`, `.github/`, `.nojekyll`, `README.md` and `.gitignore`.
5. Commit the uploaded files to the `main` branch.
6. Open **Settings → Pages**. Under **Build and deployment**, choose **GitHub Actions** as the source.
7. Open the **Actions** tab and wait for the workflow named **Deploy BMI Calculator to GitHub Pages** to finish successfully.
8. Your site will be available at:

   `https://YOUR-GITHUB-USERNAME.github.io/REPOSITORY-NAME/`

   Replace the placeholders with your GitHub username and repository name.

## Important upload check

GitHub's web uploader can make it easy to accidentally upload only the files inside one subfolder. Before committing, verify that `index.html` is visible at the top level of the repository and that the workflow is at `.github/workflows/deploy.yml`. GitHub Pages will not find the home page if `index.html` is buried inside an extra folder.

## Local preview

Double-click `index.html` to open it in a modern browser. The calculator works without a local server.

## Customisation

- Page title and content: `index.html`
- Appearance: `assets/css/style.css`
- BMI calculations and validation: `assets/js/app.js`

## BMI interpretation notice

The calculator presents standard adult BMI categories as a screening reference, not a diagnosis. BMI does not directly measure body fat and may not be appropriate as a standalone assessment for every person. The tool does not calculate child or adolescent BMI percentiles.
