Given the '::'-separated data.

**[InputFile]**
```csv
rating::user::movie::time
9::userA::movieA::5
4::userA::movieB::10
5::userB::movieB::3
4::userB::movieC::8
4::userC::movieA::8
8::userC::movieC::11
3::userD::movieA::2
7::userD::movieC::11
```

### Supported Instructions
* `-infile [InputFile]`: input file name
* `-outfile [OutputFile]`: output file name
* `-target 0`: split data according to column 1
* `-sep '::'`: split data by '::'
* `-ratio 0.8:0.2:0.5`: split targets to 80%/20% as training/testing, 50% of testing data for training
* `-header 1`: skip header

```python
python DataSplit.py -infile [InputFile] -outfile [OutputFile] -target 0 -sep '::' -ratio 0.8:0.2:0.5 -header 1
```

It's able to get one **[OutputFile].train** and one **[OutputFile].test**.

**[OutputFile].train**
```csv
9::userA::movieA::5
4::userA::movieB::10
5::userB::movieB::3
4::userC::movieA::8
8::userC::movieC::11
3::userD::movieA::2
```
**[OutputFile].test**
```csv
4::userB::movieC::8
7::userD::movieC::11
```