# Project overview

R Versio 2024.12.1+563 (2024.12.1+563)

Document type: Quarto Document 

Engine: knitr

format: # uncomment html for pdf rendering
html: Used for faster rendering


- While writing / debugging: render HTML → see it in the Viewer.
- For final submission: render PDF → upload the generated .pdf.

## Viewer

For smooth viewing in RStudio:

Ensure RStudio is set to use the Viewer for HTML
In RStudio:

1. Go to **Tools → Global Options…**

2. Go to **R Markdown** (or **Quarto** tab, depending on your RStudio version)

3. Find **“Show output preview in”**

4. Select **Viewer Pane**

--- 

## GIT

RStudio Git not recommended.
If started GIT in RStudio, the unsuccesful connection to Git requires 
starting from the beginning with new folder. 

## CLI for clone

```
cd ~/Aalto/CS-E5710          # or any preferred parent directory
git clone git@github.com:KladeRe/BDA-project.git
cd BDA-project
```


## CLI to start the project

```
cd ~/path/to/BDA-project
```

```
git init
```

```
git add .
```


```
git commit -m "project comment"
```


```
git remote add origin git@github.com:KladeRe/BDA-project.git
```


```
git remote -v
```

This should show:

```
origin  git@github.com:KladeRe/BDA-project.git (fetch)
origin  git@github.com:KladeRe/BDA-project.git (push)
```

```
git branch -M main
git push -u origin main
```

Local project is now connected to GitHub.

---

## Workflow

```
# First time only
git clone git@github.com:KladeRe/BDA-project.git
cd BDA-project

# Each work session
git pull                  # get latest
# edit files
git add .
git commit -m "Message"
git push
``` 

## {r}

#### Use 
```
{r CRAN_mirror, echo=FALSE}
```
to delete the code chunk from rendering.

#### Use 
```
{r library_install, include=FALSE} 
```
to delete the chunk and the output.






