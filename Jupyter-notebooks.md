## Opening a notebook from your Anaconda environment
This video shows how I open the jupyter notebook (.ipynb files) from the Anaconda terminal using the kernel of my Anaconda environment. 
 
**Requirements**
- Anaconda and conda
- Jupyter Lab (recommended more advanced interface) or jupyter notebook 
- package nb_conda_kernels -> you might need this package to find the kernel of your conda environment in jupyter lab


[![IMAGE ALT TEXT HERE](<img src="https://github.com/Neuroling/neuroling.github.io/assets/13642762/83207006-7279-402b-97f8-85b6dccc32a2" width="48">)](https://drive.google.com/file/d/1P3XyayUL5uPItWcNkja3Nj3zscwVjo2o/preview)
 

<img src="https://github.com/favicon.ico" width="48">
[![IMAGE ALT TEXT HERE](https://github.com/Neuroling/neuroling.github.io/assets/13642762/83207006-7279-402b-97f8-85b6dccc32a2)](https://drive.google.com/file/d/1P3XyayUL5uPItWcNkja3Nj3zscwVjo2o/preview)
 

## Rendering it nicely with Quarto 
You may want to render an html, pdf or doc version of your ipynb into another folder. 
You can use Quarto to render it NICELY , with additional features like code folding, tabs, callouts, etc. In general, better formatting. 

- Install Quarto
- In the terminal, go to the folder where your ipynb and type : `quarto render yourreport.ipynb --to html`
- Even better, you might want to render the html in a different folder than that containing the code. For that you need a simple file named `_quarto.yml` in the same directory as your notebook file.  The file content can contain something like this: 

```
project:
  type: default
  output-dir: ..\..\Docs\Reports
```
