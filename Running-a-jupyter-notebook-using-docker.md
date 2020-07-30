In this page we will sketch out the files needed for a dockerised jupyer notebook. All these files should be placed in a folder along with a folder called `data` where the produced notebooks will be kept. It is recommended you put the fetched paper's cproject folder in the data folder in order to allow access to them from within the notebook. The folder will have the format:

```
jupyter-
       ｜-Dockerfile
       ｜-requirements.txt
       ｜-run_notebook.sh
       ｜-data-
              ｜-results
```

Dockerfile
```
FROM python:3.6

ADD ./requirements.txt /

RUN pip install -r requirements.txt

RUN apt-get update

RUN apt-get -y install ipython

RUN pip install jupyter

CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--allow-root", "--notebook-dir=/data/"]
```

requirements.txt
```
numpy==1.17.4
scipy==1.4.1
requests==2.22.0
mysqlclient==1.4.4
python-dateutil==2.8.1
networkx==2.3
psycopg2==2.8.4
scikit-learn==0.22.1
pandas==0.25.3
wordcloud==1.6.0
nltk==3.4.5
dateparser==0.7.2
tensorflow
keras==2.3.1
neo4j==1.7.6
h5py==2.10.0
spacy==2.2.4
pdfminer3
```

run_notebook.sh
```
#!/usr/bin/env bash

docker build -t openvirus_tests_notebook:0.0.0 .

docker run -it \
 -p 8888:8888 \
 -v $(pwd)/data:/data \
 openvirus_tests_notebook:0.0.0

```

Once you have all these files run run_notebook.sh (you may need to run chmod in order to give yourself the required permissions) and then wait for the notebook to finish building (you will only need to do this once). When it is finished you will be shown a localhost address. Copy paste this into your browser and you will be good to go.