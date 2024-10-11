### Background
Historically, identifying tobramycin resistance in _Acinetobacter baumannii_ has been difficult using automated methods. Here we will look for _A. baumannii_ isolates that have conflicting phenotypes (i.e., tobramycin resistance with one method and susceptibility with another method). 

### Exercises
Login to NCBI account if you have not already done so. This is necessary to be able to do some of the exercises below.

* Go to Isolates Browser: [[https://www.ncbi.nlm.nih.gov/pathogens/isolates/]]
* Use command: 
```
AST_phenotypes:tobramycin=R AND (AST_phenotypes:tobramycin=I OR AST_phenotypes:tobramycin=S)
```
* Link: [[https://www.ncbi.nlm.nih.gov/pathogens/isolates/#AST_phenotypes:tobramycin=R%20AND%20(AST_phenotypes:tobramycin=I%20OR%20AST_phenotypes:tobramycin=S)]]
![](https://github.com/ncbi/workshop-asm-ngs-2024/blob/main/images/IsolatesBrowserimage1-1v1.png)
* Go to Filters (will insert image)
* Go to Organism group; note there are two species–also note counts of isolates in each species
* Select "Acinetobacter baumannii" box
![](https://github.com/ncbi/workshop-asm-ngs-2024/blob/main/images/IsolatesBrowserimage1-2v1.png)
Now all _A. baumannii_ isolates with conflicting phenotypes will be displayed. This display can be downloaded as a .tsv file.
[](https://github.com/ncbi/workshop-asm-ngs-2024/blob/main/images/IsolatesBrowserimage1-3v1.png)

Click Cross-Browser Selection button, and then select MicroBIGG-E, so we can look at the resistance elements.
![](https://github.com/ncbi/workshop-asm-ngs-2024/blob/main/images/IsolatesBrowserimage2-1v1.png)

![](https://github.com/ncbi/workshop-asm-ngs-2024/blob/main/images/IsolatesBrowserimage2-2v1.png)

* In Filters, go to Subclass and select "TOBRAMYCIN"
* Then in Filters, open Element Symbol. This will provide a list of resistance elements associated with tobramycin resistance in these isolates with counts for each element.
![](https://github.com/ncbi/workshop-asm-ngs-2024/blob/main/images/IsolatesBrowserimage2-3v1.png)

Click Cross-Browser Selection button (image), and then select AST Browser to compare phenotypes.
* In Filters, select Antibiotic "tobramycin"
![](https://github.com/ncbi/workshop-asm-ngs-2024/blob/main/images/IsolatesBrowserimage3-1v1.png)

* Note the additional information such as testing method and so on.
* These data can be downloaded as a .tsv file.
* For the curious, Vitek is S/I, Phoenix is I/R, and Microscan is R.




