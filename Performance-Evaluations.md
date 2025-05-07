# Evaluation for ISWC 2025 Submission
 - The data, the LaTex source files and the produced PDFs that we used in our submission are in the folder `evaluation/ISWC`
 - RDFmutate can be used to generate the data for the evaluation and LaTex can be used to produce the plots.
	 - requirements:
		 + an version of Java (we used Java 17)
		 + an installation of `pdflatex`
 	- run the following to reproduce the evaluation (run time: ~2h):
 	```
 	cd evaluation
 	./iswcEvaluation.sh 
 	```
 	- run the following to run the evaluation with fewer data samples (run time: ~10min):
 	```
 	cd evaluation
 	./iswcEvaluation.sh 
 	```

# Evaluation for Publication at ISSRE 2024
 - The reviewed artifact is available on [Zenodo](https://doi.org/10.5281/zenodo.13325715)
 - You can also consult the branch [issre](https://github.com/Edkamb/OntoMutate/tree/issre) to find the data used for the evaluation and detailed explanations how to reproduce our results.