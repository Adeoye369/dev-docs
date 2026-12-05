# Latex Documentation

- First install *TexMaker* the IDE and then install *Miktex* for package installation management


## Basic Docuemnt

This basic is specific to the project I am working on

```tex
\documentclass[12pt]{article}

\usepackage[dvips]{graphicx}    %package that does pdfs
\usepackage{color}              %this needs to be here 
\usepackage{xcolor}
\usepackage{array}
 \usepackage{amssymb} % math symbols package
\usepackage[margin=1.25in]{geometry} % for margins


\title{The New Normal Equation Diagram}
\author{J.A. Adegbite}
\begin{document}


\section{Hello Latex}

Here are some context \textbf{this is bold}


\end{document}
```
![alt text](img/image.png)

## Basic Drawing with `tikzpicture`

<div class="grid" markdown>

```tex
\begin{center}
\section*{A Triangle}
\begin{tikzpicture}

\pgfmathsetmacro {\A} {10}

% Drawing scope
\begin{scope}[xscale=1, yscale=1]

% draw the triangle
\draw (0,0)--++(0:5)--++(90:\A)-- cycle;

% draw the triangle sign
\begin{scope}[xshift=5cm, xscale=-1]
\draw (0.2, 0)|-(0,0.2);
\end{scope}

\end{scope}

\end{tikzpicture}
\end{center}
```

![alt text](img/image-1.png)

</div>