# Resume

My resume built with LaTeX using the awesome-cv template.

## 🚀 Quick Start

### Prerequisites

You will need to have `xelatex` installed on your machine.

**Windows:** Install [MiKTeX](https://miktex.org/download)  
**macOS:** Install [MacTeX](https://www.tug.org/mactex/)  
**Linux:** `sudo apt install texlive-xetex texlive-latex-recommended texlive-latex-extra`

### Usage

1. **Edit your CV data** in the `cvs/` folder:
   - For English: Edit `cvs/cv_data_carlos_en.tex`
   - For Spanish: Edit `cvs/cv_data_carlos_es.tex`
   - Or create your own: `cvs/cv_data_yourname_en.tex`

2. **Point the main file** to your data:
   ```latex
   % In resume.tex, line 54:
   \input{cvs/cv_data_carlos_en.tex}  % Change this line
   ```

3. **Compile the PDF**:
   ```bash
   xelatex -interaction=nonstopmode -output-directory=./.build resume.tex
   ```

**VS Code users:** Use the LaTeX Workshop extension. Settings are configured in `.vscode/settings.json`.

## 📁 Project Structure

```
resume-public/
├── resume.tex                     # 🎯 Main file (compile this)
├── cvs/                          # 📝 CV data folder
│   ├── cv_data_carlos_en.tex     # English version
│   └── cv_data_carlos_es.tex     # Spanish version
├── awesome-cv.cls                # Template class
├── fontawesome.sty               # Icon fonts
└── fonts/                        # Font files
```

## 📝 Customization

### Personal Information
Edit the personal info section in your `cvs/cv_data_*.tex` file:
```latex
\newcommand{\cvFirstName}{Your Name}
\newcommand{\cvLastName}{Your Surname}
\newcommand{\cvEmail}{your.email@example.com}
\newcommand{\cvPhone}{(+XX) XXXXXXXXXX}
\newcommand{\cvLocation}{Your City, Your Country}
\newcommand{\cvLinkedIn}{https://linkedin.com/in/your-profile}
```

### Language
Set the language in your data file:
```latex
% At the top of cvs/cv_data_*.tex
\newcommand{\cvLang}{en}  % 'en' for English, 'es' for Spanish
```

The main template will automatically use the correct labels (Skills/Habilidades, Experience/Experiencia, etc.).

### Adding/Removing Work Experience
Edit the `\loadExperienceData` command in your data file:
```latex
\newcommand{\loadExperienceData}{
    % Experience 1
    \cventry
    {Job Title}
    {Company Name}
    {City, Country}
    {Start Date -- End Date}
    {\begin{cvitems}
        \vspace{0.5mm}
        \item {Achievement or responsibility 1}
        \item {Achievement or responsibility 2}
        \item {Achievement or responsibility 3}
    \end{cvitems}}
    
    % Experience 2
    \cventry
    {Another Job Title}
    {...}
    {...}
    {...}
    {\begin{cvitems}
        \item {...}
    \end{cvitems}}
    
    % Add as many as you need
}
```

### Skills
Modify the skills variables:
```latex
\newcommand{\cvSkillLanguages}{Python, Go, Rust, C++}
\newcommand{\cvSkillFrameworks}{Django, FastAPI, React}
\newcommand{\cvSkillDatabases}{PostgreSQL, MongoDB, Redis}
\newcommand{\cvSkillTechnologies}{Kubernetes, AWS, Terraform, GitHub Actions}
\newcommand{\cvSkillPractices}{TDD, DDD, Microservices, Event-Driven Architecture}
```

### Colors
Change the color theme by editing line 42 in `resume.tex`:
```latex
\colorlet{awesome}{awesome-skyblue}  % Options: emerald, skyblue, red, pink, orange, nephritis, concrete, darknight
```

Or define a custom color:
```latex
\definecolor{awesome}{HTML}{CA63A8}
```

## 🎯 Examples

### Multiple CVs for Different Roles
Create specialized data files:
```
cvs/
├── cv_data_carlos_fullstack_en.tex    # Full-stack developer focus
├── cv_data_carlos_backend_en.tex      # Backend engineer focus
├── cv_data_carlos_devops_en.tex       # DevOps engineer focus
└── cv_data_carlos_manager_en.tex      # Technical manager focus
```

Then change the input line in `resume.tex` for each build.

### Team Usage
Each team member creates their own data file:
```
cvs/
├── cv_data_john_en.tex
├── cv_data_maria_es.tex
├── cv_data_ahmed_en.tex
└── cv_data_sarah_en.tex
```

## 🔧 Advanced Usage

### Batch Build Script (PowerShell)
Create `build_all.ps1`:
```powershell
# Build English version
(Get-Content resume.tex) -replace 'cv_data_carlos_.*.tex', 'cv_data_carlos_en.tex' | Set-Content resume.tex
xelatex -jobname=carlos_en -interaction=nonstopmode -output-directory=./.build resume.tex

# Build Spanish version  
(Get-Content resume.tex) -replace 'cv_data_carlos_.*.tex', 'cv_data_carlos_es.tex' | Set-Content resume.tex
xelatex -jobname=carlos_es -interaction=nonstopmode -output-directory=./.build resume.tex

# Restore to English
(Get-Content resume.tex) -replace 'cv_data_carlos_.*.tex', 'cv_data_carlos_en.tex' | Set-Content resume.tex
```

## 📄 License

Template: [Awesome-CV](https://github.com/posquit0/Awesome-CV) - CC BY-SA 4.0

## 🔗 Alternative

You can also use [Overleaf](https://www.overleaf.com) to build and edit your LaTeX online.

---

### Migration from Old Versions

If you have the old modular files (`cv_config.tex`, `cv_lang.tex`, etc.), the content has been merged into:
- **Visual config** → `resume.tex` (lines 26-48)
- **Data & content** → `cvs/cv_data_*.tex` files
- **Language logic** → `resume.tex` (lines 59-75)

Simply update your data in the new `cvs/` files and delete the old modular files.