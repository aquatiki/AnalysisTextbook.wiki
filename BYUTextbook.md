There is an environment to eat margins to a desired amount, but it is for one page at a time

     \begin{adjustwidth}{-2in}{-1.5in}
     \end{adjustwidth}


Notes can be put inside the equation by the number:

    \begin{equation}
    E=mc^2, \numnote{(Einstein's famous equation)}
    \end{equation}

inside the equation by the equation:

    \begin{equation}
    E=mc^2, \innote{\qquad (Einstein's famous equation)}
    \end{equation}

or out in the margin

    \begin{equation}
    E=mc^2, \outnote{(Einstein's famous equation)}
    \end{equation}

### Example ###
It's an environment, so use `\begin{example}` and `\end{example}`.  In the middle, there is **\exProblem** and **\exSolution**

## Figures ##
There is **marginfig** with takes optional vertical shift, file name, and caption.

There is also **inlinefig** which just takes the file name, and caption.

**Wide figure** are achieved like this:

    \begin{figure}[b]
    \inneralign{\includegraphics{filename}}
    \caption{caption}
    \end{figure}

**personfeature** is cool.  There is an optional vertical shift, file name, person name, dates, text

**marginnotes**  : 

    \reminder{\lefthand}{A reminder is basically just a marginpar with
    a little icon next to it.}

**columntable** takes an optional vertical shift, height, and content