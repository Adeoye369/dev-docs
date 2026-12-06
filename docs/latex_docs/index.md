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

## Recurring Triangle Note

<figure markdown style="width: 50%">
![alt text](img/diag_note.png)

<figcaption> Note showing How it works </figcaption>
</figure>

```tex
\begin{center}
\section*{A Triangle}
\begin{tikzpicture}

\pgfmathsetmacro {\a} {10}

\pgfmathsetmacro {\aR} {6.4}
\pgfmathsetmacro {\aL} {3.6}

\pgfmathsetmacro {\k} {4.8}

% calculate a and b using k and aL and aR respectively
\pgfmathsetmacro {\b} {sqrt((\k*\k) + (\aR*\aR))}
\pgfmathsetmacro {\c} {sqrt((\k*\k) + (\aL*\aL))}

% calculate right angle AR and left angle AL
\pgfmathsetmacro {\AR} {atan(\k / (\aR))}
\pgfmathsetmacro {\AL} {atan(\k / (\aL))}


% Drawing scope
\begin{scope}[xscale=1, yscale=1]

% draw the triangle
\draw (0,0)--++(0:\aR)--++(180-\AR:\b)-- cycle;
\draw (0,0)--++(0:-\aL)--++(\AL:\c)-- cycle;

\end{scope}

\end{tikzpicture}
\end{center}
```

### Setting up `\newcommand` (function)

![alt text](img/image-2.png)

```tex
\begin{tikzpicture}

% Note that for \newcommand[2], only the first element is optional
% #1 => can be optional, #2 => is mandatory

\newcommand{\RecurrVertTriangle}[2][black]{

\pgfmathsetmacro {\a} {10}

\pgfmathsetmacro {\aR} {6.4}
\pgfmathsetmacro {\aL} {3.6}

\pgfmathsetmacro {\k} {#2}

% calculate a and b using k and aL and aR respectively
\pgfmathsetmacro {\b} {sqrt((\k*\k) + (\aR*\aR))}
\pgfmathsetmacro {\c} {sqrt((\k*\k) + (\aL*\aL))}

% calculate right angle AR and left angle AL
\pgfmathsetmacro {\AR} {atan(\k / (\aR))}
\pgfmathsetmacro {\AL} {atan(\k / (\aL))}


% Drawing scope
\begin{scope}[xscale=1, yscale=1]

% draw the triangle: NOTE - using #1 for optional color
\draw [color=#1](0,0)--++(0:\aR)--++(180-\AR:\b)-- cycle;
\draw [color=#1](0,0)--++(0:-\aL)--++(\AL:\c)-- cycle;


\end{scope}
}

\begin{scope}[rotate=90, yscale=-1]

\RecurrVertTriangle{1};
\RecurrVertTriangle{2};
\RecurrVertTriangle{3};
\RecurrVertTriangle{9};
\RecurrVertTriangle[purple]{4.8};

\draw (0,-5) -- (0,10);
\end{scope}

\end{tikzpicture}
```