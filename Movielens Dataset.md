### [Movielens 1M/10M](http://grouplens.org/datasets/movielens/) Dataset

Generate pure **User-Item** matrix in libSVM-like format:
```python
python DataEncode.py -task 'data2sparse' -infile ml-1m/ratings.dat -outfile [Outputfile] -sep '::' -target 2 -cat 0,1 -header 0
```

Generate **User-Item-Time** matrix in libSVM-like format:
```python
python DataEncode.py -task 'data2sparse' -infile ml-1m/ratings.dat -outfile [Outputfile] -sep '::' -target 2 -cat 0,1 -num 2 -header 0
```