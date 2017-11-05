
Welcome ! We appreciate very much your interest in using and or contributing to ``hytool`` and hope that the toolbox will help you interpreting hydrogeological data. 

``hytool`` contains a rather large number of analytical solutions for the interpretation of hydraulic tests around wells. But there are still many solutions that are not available because of limited resources and time to code them. Extending the code to other kind of analytical solutions or to include tracer tests will be very much appreciated. Your participation is therefore very welcome.

# How to use ``hytool``

The simplest to use ``hytool`` is to follow the [installation procedure](https://github.com/UniNE-CHYN/hytool/wiki/Installation)   and to look at the basic example in the matlab documentation.

## Got a problem ?

We have been working hard to make the code as robust and reliable as possible.  
Most of the obvious bugs have been already found and should not be present. But it's not impossible that you may encounter a problem.  If you find a problem, please post an [issue](https://github.com/UniNE-CHYN/hytool/issues) and I will try to respond as soon as possible. 

# How to contribute

If you are interested in contributing, here are a few ideas on what could be useful and what would be very much appreciated.

First, if you find a bug and can correct it directly, that will be wonderful and will help others for sure. So please don't hesistate in sharing your corrections.

Then, among the different ideas that could be developped around ``hytool``, one would be to extend the current toolbox by adding new analytical solutions or new methods for interpretation. For example, the interpretation of pumping test data in unconfined aquifers could be improved by adding the Neuman (1972) solution or the more recent works of Moench and colleagues. Other more recent solutions are also obviously very welcome.

Another idea would be to translate the code in python or Julia to allow to use the tools on a completely open environment. Some preliminary attempts have been made in Python and in R ([hytool in R](http://www.hydrogeoexpert.com/tuto-hytool1.php)), but they are still incomplete and some contributions from the community could be very valuable to all.

## Workflow

The preferred workflow for contributing to ``hytool`` is to fork the
`hytool repository <https://github.com/UniNE-CHYN/hytool>` on
GitHub, clone, and develop on a branch. Steps:

1. Fork the `array_split repository <https://github.com/array-split/array_split>`_
   by clicking on the 'Fork' button near the top right of the page. This creates
   a copy of the code under your GitHub user account. For more details on
   how to fork a repository see `this guide <https://help.github.com/articles/fork-a-repo/>`_.

2. Clone your fork of the ``array_split`` repo from your GitHub account to your local disk::

   $ git clone git@github.com:YourLogin/array_split.git
   $ cd array_split

3. Create a ``feature`` branch to hold your development changes::

   $ git checkout -b my-feature

   Always use a ``feature`` branch. It's good practice to never work on the ``master`` branch!

4. Develop the feature on your feature branch. Add changed files
   using ``git add`` and then ``git commit`` files::

      $ git add modified_files
      $ git commit

   to record your changes in Git, then push the changes to your GitHub account with::

      $ git push -u origin my-feature

5. Follow 
   `these instructions <https://help.github.com/articles/creating-a-pull-request-from-a-fork>`_
   to create a pull request from your fork. This will send an email to the committers.

(If any of the above seems like magic to you, please look up the
`Git documentation <https://git-scm.com/documentation>`_ online.

Coding Guidelines
-----------------

1. Unit test new code using python `unittest <https://docs.python.org/3/library/unittest.html>`_
   framework.

2. Ensure `unittest <https://docs.python.org/3/library/unittest.html>`_ coverage is good (``>90%``)
   by using the `coverage <https://pypi.python.org/pypi/coverage>`_ tool::
   
      $ coverage run --source=array_split --omit='*logging*,*unittest*,*rtd*' -m array_split.tests
      $ coverage report -m

3. Ensure style by using `autopep8 <https://pypi.python.org/pypi/autopep8>`_
   and `flake8 <https://pypi.python.org/pypi/flake8>`_ compliance::

      $ autopep8 -r -i -a --max-line-length=100 array_split
      $ flake8 array_split

4. Use docstrings for API documentation and ensure that it builds with sphinx (without warnings)
   and renders correctly::
   
      $ python setup.py build_sphinx

   produces top level html file ``docs/_build/html/index.html``.

Code of Conduct
---------------

``array_split`` adheres to the
`Python Code Quality Authority’s Code of Conduct <http://meta.pycqa.org/en/latest/code-of-conduct.html>`_.
 
