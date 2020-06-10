This page is rough outline of how to use the AMI3 tools via Docker.  This provides a simple way to download the whole software package, but can be a bit clumsy to work with.

First, you need [Docker](https://docs.docker.com/get-docker/) to be installed, of course.

Then, you need to make sure you have the most recent version of the tools:

```
docker pull anjackson/ami3
```

This might take a while. Note that this is built from the `anjackson` fork of `ami3`, so might be a bit out of date sometimes. (We should set up a Docker build of the main repo.).

Once downloaded, you can run it like this:

```
docker run -it anjackson/ami3 ami --help
```

and the current command-line help message will show.

However, to do anything useful, we need to use a [Docker volume](https://docs.docker.com/storage/) to make our own local files available inside the container.  I tend to use the following pattern:

```
docker run -it -v $PWD:/host anjackson/ami3 ami --help
```

The `-v $PWD:/host` bit takes your current working directory and makes it available inside the container as `/host`.  For example, to run the `makeproject` command to set up a new empty `ami3` project called `testproject`, you can use:

```
mkdir testproject
docker run -it -v $PWD:/host anjackson/ami3 ami -p /host/testproject makeproject --rawfiletypes pdf
```

The first command just makes a directory.  The second adds the `.json` file needed for it to be a proper `ami3` project.

## Downloading PDFs from Medrxiv

```
docker pull anjackson/scrapy-cm
```

```
docker run -ti -v $PWD/testproject:/CProject -e HTTPS_PROXY=${HTTPS_PROXY} anjackson/scrapy-cm scrapy crawl medrxiv -a "query=monte-carlo AND Tom"
```

```
docker run -ti -v $PWD/testproject:/CProject -e HTTPS_PROXY=${HTTPS_PROXY} anjackson/scrapy-cm scrapy crawl ethosapi -a "query=\"climate change\" AND refugees"
```

## Convert PDFs to HTML

```
docker run -ti -v $PWD:/host anjackson/ami3 ami -p /host/testproject pdfbox --pdf2html
```

This can be rather slow.

## Search the set of documents using dictionaries

```
docker run -ti -v $PWD:/host anjackson/ami3 ami -p /host/testproject search --dictionary country --dictionary funders
```

Output will be in `testproject`, 