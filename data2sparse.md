### Supported Instructions
* `-task 'dsplit'`: do data splitting
* `-infile [InputFile]`: input file name
* `-outfile [OutputFile]`: output file name
* `-target 0`: split data according to column 1
* `-sep '::'`: split data by '::'
* `-ratio 0.8:0.2:0.5`: split targets to 80%/20% as training/testing, 50% of testing data for training
* `-header 1`: skip header

```python
python main.py -task 'dsplit' -infile [InputFile] -outfile [OutputFile] -target 0 -sep '::' -ratio 0.8:0.2:0.5 -header 1
```
