# installing and running `ami3`

## what is `ami3` and why do we need it?

`ami` is a framework for gathering, searching, transforming scholarly publications, oriented towards STEMM (Science, technology, Engineering, Medicine, Maths).

## where do I get `ami`

### building locally (recommended)

The repository is at: https://github.com/petermr/ami3 

You will need `git` installed. Clone it using 
```
git clone https://github.com/petermr/ami3.git
```

### running from jar files
The repository is at: https://github.com/petermr/ami3-jars .

We may change this to use Github in a better way. 


## How do I build / install `ami`?

You will need Maven installed. Assume `ami3` has been cloned to `home/my/software/ami3` (you don't have to use these names)
  
Then 
```
cd home/my/software/ami3
git pull 
mvn install -Dmaven.test.skip=true 
```

#### setting the path

Set the path for `ami3/target/appassembler/bin` and `ami3/target/appassembler/repo` in your system that are build in `ami3` cloned repo folder.

My path includes ```home/my/software/ami3/target/appassembler/bin```
(NOTE : The path varies according to the directory where you have cloned your `ami3` repo)