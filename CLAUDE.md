# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a LaTeX-based CV/Resume repository using the AltaCV template (v1.3.2) by LianTze Lim. The main CV document is for Mohamed Almahdy, a Mobile Applications Developer with experience in Android (Kotlin/Java), iOS (Swift), and Kotlin Multiplatform.

## File Structure

- `src/main.tex` - Main CV document containing all content and formatting
- `src/altacv.cls` - AltaCV document class (template framework)
- `src/` - Contains supporting files (images, icons, bibliography)
- `out/` - Build output directory (generated PDFs and LaTeX build artifacts)

## Building the CV

### Compilation Commands

**Standard build (pdfLaTeX):**
```bash
pdflatex -output-directory=out src/main.tex
```

**With bibliography (if using citations):**
```bash
pdflatex -output-directory=out src/main.tex
biber out/main
pdflatex -output-directory=out src/main.tex
```

**Alternative compilers:**
- XeLaTeX: `xelatex -output-directory=out src/main.tex`
- LuaLaTeX: `lualatex -output-directory=out src/main.tex`

Note: XeLaTeX or LuaLaTeX are required if using academicons package.

### Output

The compiled PDF will be located at: `out/main.pdf`

## Document Architecture

### Color Scheme
The CV uses a custom professional color palette defined in `main.tex`:
- PrimaryColor: Deep Blue-Gray (#2C3E50) - headings and main text
- SecondaryColor: Charcoal Gray (#3D3B40) - subheadings
- TertiaryColor: Dark Steel Blue (#2A3D45) - accents
- BackgroundColor: Soft Light Gray (#F8F8F8)

Platform-specific colors (GitHub, LinkedIn, Kotlin, Android, iOS, Swift) are also defined for consistent branding.

### Layout Structure
The document uses the `paracol` package for a two-column layout:
- **Column 1 (67%)**: Experience, Projects (organized by platform: Android, iOS, KMP)
- **Column 2 (33%)**: Languages, Frameworks, Tools, Education, Skills

The `\columnratio{0.33}` command controls the column width ratio.

### Fonts
- Uses Roboto Slab and Lato fonts
- pdfLaTeX: Uses `roboto` and `lato` packages
- XeLaTeX/LuaLaTeX: Uses system fonts via `fontspec`

### Key LaTeX Commands (AltaCV-specific)
- `\cvsection{Title}` - Major section headings
- `\cvsubsection{Title}` - Subsection headings
- `\cvevent{Title}{Subtitle}{Date}{Location}` - Job/project entries
- `\cvtag{Text}` - Skill tags
- `\cvrepo{Text}{URL}` - Repository/link references
- `\divider` - Visual separator between entries
- `\switchcolumn` - Switch between paracol columns

## Making Changes

### Updating Personal Information
Personal details are defined in the header section (lines 111-120):
```latex
\name{Name}
\tagline{Title}
\personalinfo{
  \email{email@example.com}
  \mobile{phone}
  \location{Location}
  ...
}
```

### Adding New Experience
Use the `\cvevent` command within the Experience section:
```latex
\cvevent{Job Title}{| \href{url}{Company}}{Dates}{Location}
\begin{itemize}
\item Achievement or responsibility
\end{itemize}
\divider
```

### Adding New Projects
Projects are organized by platform (Android, iOS, KMP). Use appropriate section colors and icons:
- Android: `\color{AndroidGreenColor}\faAndroid`
- iOS: `\color{SwiftOrangeColor}\faApple`
- KMP: `\color{KotlinPurbleBlueColor}\kotlinicon`

### Modifying Colors
Color definitions are in lines 44-68. Modify hex values in `\definecolor{ColorName}{HTML}{HEXCODE}`.

## Development Workflow

1. Edit `src/main.tex` with content changes
2. Compile with pdfLaTeX (or XeLaTeX/LuaLaTeX)
3. Review output in `out/main.pdf`
4. Iterate as needed

## Linting

When making changes, ensure:
- Proper LaTeX syntax and balanced braces
- Consistent use of custom commands (`\cvevent`, `\cvtag`, etc.)
- Maintained color scheme consistency
- Proper hyperlink formatting with `\href{url}{text}`
- Line length and readability (though LaTeX handles most formatting)
