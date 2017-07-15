Basics of axes and grids

    \begin{tikzpicture}[xscale=0.65,yscale=0.35]
	\draw [thick, ->] (-0.3,0) -- (10.3,0) node[anchor=south] {$y$};
	\draw [thick, ->] (0,-0.3) -- (0,10.3) node[anchor=west] {$x$};
	\draw [thin] (0,0) grid (10,10);
    \end{tikzpicture}
