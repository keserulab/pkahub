# <img height="35" alt="logo" src="static/home/images/logo.png" /> pKahub
Welcome to pKahub, the largest online collection of experimental pKa data for small molecules, 
systematically annotated with macroscopic charge state transitions.


## Usage

pKahub is hosted at: [pkahub.ttk.hu](http://pkahub.ttk.hu).


See the [About page](http://pkahub.ttk.hu/about) for information on core purpose and methodology. 

## Setting up new database
create conda/mamba environment and install the packages in requirements.txt<br>
then run:
```
python manage.py makemigrations
python manage.py migrate
python manage.py setupdb
```

## 💬 Feedback

We welcome community testing and feedback. To share observations about performance or suggestions for new features, please reach out via [email](mailto:pkahub@ttk.hu).

## Citation
  
If you use pKahub in your research, please cite our paper:

Levente Sipos-Szabó, Dávid Bajusz, György T. Balogh, György M. Keserű; Benchmarking pKa Prediction Algorithms against an Extensive, Public Data Set. J. Chem. Inf. Model. 27 April 2026; 66 (8): 4607–4619. https://doi.org/10.1021/acs.jcim.6c00107

## License

The license of this repository applies only to the source code of the pKaHub application and does not apply to the distributed datasets. These datasets may be subject to different licensing terms depending on their respective sources. The authors impose no additional restrictions on the use, redistribution, or modification of these datasets beyond those required by the licenses or terms of their original sources.
