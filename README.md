**NOTICE:** I don't have a lot of time to maintain this library anymore, but I'll try to at least respond to questions.  If someone is interested in maintaining/developing haystack, please contact me.

[![PyPI](https://img.shields.io/pypi/status/haystack.svg?maxAge=2592000)](https://pypi.python.org/pypi/haystack)
[![PyPI](https://img.shields.io/pypi/v/haystack.svg)](https://pypi.python.org/pypi/haystack)
[![Documentation Status](https://readthedocs.org/projects/haystack/badge/?version=latest)](https://haystack.readthedocs.org/en/latest/)
[![codecov](https://codecov.io/gh/ascribe/haystack/branch/master/graph/badge.svg)](https://codecov.io/gh/ascribe/haystack)

![haystack](https://cloud.githubusercontent.com/assets/6517700/17741093/41040a64-649b-11e6-8499-48b78ddca56b.png)

haystack is a simple (now Python 3!) package for finding approximate image matches from a
corpus.  It is similar, for instance, to [pHash](http://www.phash.org/), but
includes a database backend that easily scales to billions of images and
supports sustained high rates of image insertion: up to 10,000 images/s on our
cluster!

**PLEASE NOTE:** This algorithm is intended to find nearly duplicate images -- think copyright
violation detection.  It is **NOT** intended to find images that are conceptually similar.
For more explanation, see [this issue](https://github.com/ascribe/haystack/issues/62) or
[this video](https://www.youtube.com/watch?v=DfWLBzArzKE).

Based on the paper [_An image signature for any kind of image_, Wong et
al](http://www.cs.cmu.edu/~hcwong/Pdfs/icip02.ps).  There is an existing
[reference implementation](https://www.pureftpd.org/project/libpuzzle) which
may be more suited to your needs.

The folks over at [Pavlov](https://usepavlov.com/) have released an excellent
[containerized version of haystack](https://github.com/pavlovml/match) for
easy scaling and deployment.

# Cadastro_de_Alunos

### [Install and setup haystack](http://haystack.readthedocs.io/en/latest/start.html)

Once you're up and running, read these two (short) sections of the documentation to get a feel
for what haystack is capable of:

### [Image signatures](http://haystack.readthedocs.io/en/latest/signatures.html)
### [Storing and searching images](http://haystack.readthedocs.io/en/latest/searches.html)
