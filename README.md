# <img height="35" alt="logo" src="static/home/images/logo.png" /> pKahub
Welcome to pKahub, the largest online collection of experimental pKa data for small molecules, 
systematically annotated with macroscopic charge state transitions.


## Usage

pKahub is hosted at: [pkahub.ttk.hu](http://pkahub.ttk.hu).


See the [About page](http://pkahub.ttk.hu/about) for information on core purpose and methodology. 

## Setting up the database

The database is built entirely from files in this repository: the TSV tables in `build/datafiles/data/`,
the dataset configs in `build/datasetconfigs/` and the sources in `build/sourcesconfigs/`
(file formats are described in [build/readme.md](build/readme.md)).

### 1. Install the dependencies

```
mamba create -n pkahub python=3.12
mamba activate pkahub
pip install -r requirements.txt
```

### 2. Create the database tables

```
python manage.py migrate
```

The migration files are tracked in git. If you change a model, run `python manage.py makemigrations`
and commit the new migration file together with the model change.

### 3. Build the data

```
python manage.py setupdb
```

This **clears the database** (type `yes` when asked) and then:

1. loads the sources, datasets, molecules and experimental pKa datapoints,
2. loads the microspecies, draws an image of each one into `static/home/molimages/` and calculates their populations,
3. writes the download files for the Datasets page into `static/home/flatfiles/` (`create_flatfiles`).

The full build draws ~145,000 microspecies images, so it takes a while.
To check that everything works first, `python manage.py setupdb --testmode` builds a small
subset (1,251 molecules, 1,414 datapoints) in about a minute.

The images and download files are generated, not tracked in git, so step 3 is needed on every new checkout or server,
otherwise the molecule images are missing and the downloads on the Datasets page return 404.
If only the download files are missing (e.g. after changing the export code), regenerate just those with:

```
python manage.py create_flatfiles
```

### 4. Run the site

```
python manage.py runserver
```

and open http://127.0.0.1:8000/.

**Note:** `db.sqlite3` is tracked in git, so a rebuild shows it as modified. Only commit it if you mean to update the shared copy.

## 💬 Feedback

We welcome community testing and feedback. To share observations about performance or suggestions for new features, please reach out via [email](mailto:pkahub@ttk.hu).

## Citation
  
If you use pKahub in your research, please cite our paper:

Levente Sipos-Szabó, Dávid Bajusz, György T. Balogh, György M. Keserű; Benchmarking pKa Prediction Algorithms against an Extensive, Public Data Set. J. Chem. Inf. Model. 27 April 2026; 66 (8): 4607–4619. https://doi.org/10.1021/acs.jcim.6c00107

## License

The license of this repository applies only to the source code of the pKaHub application and does not apply to the distributed datasets. These datasets may be subject to different licensing terms depending on their respective sources. The authors impose no additional restrictions on the use, redistribution, or modification of these datasets beyond those required by the licenses or terms of their original sources. The authors accept no responsibility or liability for
any use of the datasets or for any consequences, damages, or decisions
arising from such use. The user is solely responsible for ensuring that their
use of the data complies with the licenses or terms of the original data sources.
