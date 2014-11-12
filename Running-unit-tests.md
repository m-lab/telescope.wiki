To run all unit tests in Telescope, run the following command from the project root:

```
python -m unittest discover . '*_test.py'
```

To run these tests automatically before each commit, run the following command from the root of your repository:

```
ln -s -f ../../dev/pre-commit.sh .git/hooks/pre-commit
```