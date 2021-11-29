# Tutorial on Plant oils

# design of project

* Create a minicorpus of about 100 entries related to plant essential oils in Brazil. 
* Make semantic sections with `ami`. 
* Use `docanalysis` unsupervised to extract main terms and areas of interest.
* Use supervised dictionaries for plants, country, organization, compounds, etc.
* initial smoke-test

# file structure

* CProject = `oil_brazil`

# create minicorpus


# split sections

# run docanalysis

# log

### 2021-11-29
1. followed instructions to install `docanalysis`

````
Last login: Mon Nov 29 14:29:19 on ttys002
mannyrules@Mannys-MacBook-Pro-2021 ~ % git clone https://github.com/petermr/docanalysis.git 
Cloning into docanalysis...
remote: Enumerating objects: 1793, done.
remote: Counting objects: 100% (1793/1793), done.
remote: Compressing objects: 100% (1242/1242), done.
remote: Total 1793 (delta 594), reused 1717 (delta 539), pack-reused 0
Receiving objects: 100% (1793/1793), 1.59 MiB | 4.93 MiB/s, done.
Resolving deltas: 100% (594/594), done.
````

2.
````
cd docanalysis
````
3.
````
python setup.py install
````
gave error:

````mannyrules@Mannys-MacBook-Pro-2021 docanalysis % python setup.py install
Traceback (most recent call last):
  File "setup.py", line 8, in <module>
    import configparser
ImportError: No module named configparser
emanuelfarruda@Mannys-MacBook-Pro-2021 docanalysis % 
````

4. Did not install cleanly

after changing to `python3` and reinstalling `spacy` seems to work so far.

````
pip install configparser
````

````
emanuelfarruda@Mannys-MacBook-Pro-2021 docanalysis % pip install configparser
Collecting configparser
  Downloading configparser-5.1.0-py3-none-any.whl (19 kB)
Installing collected packages: configparser
Successfully installed configparser-5.1.0
````

and end of `setup.py` dependencies...

````
[...]

Using /Library/Frameworks/Python.framework/Versions/3.10/lib/python3.10/site-packages
Searching for sgmllib3k==1.0.0
Best match: sgmllib3k 1.0.0
Adding sgmllib3k 1.0.0 to easy-install.pth file

Using /Library/Frameworks/Python.framework/Versions/3.10/lib/python3.10/site-packages
Finished processing dependencies for docanalysis==0.0.3
emanuelfarruda@Mannys-MacBook-Pro-2021 docanalysis %     
````