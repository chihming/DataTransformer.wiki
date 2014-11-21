### Input

'::'-separated data **[InputFile]**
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

### Instructions
* `-task 'dsplit'`: split data into [OutputFile].train,[OutputFile].test
* `-infile [InputFile]`: input file name
* `-outfile [OutputFile].train,[OutputFile].test`: output file name
* `-target 0`: split data according to column 1
* `-sep '::'`: split data by '::'
* `-ratio 0.8:0.2:0.5`: split targets to 80%/20% as training/testing, give 50% data of testing targets for training
* `-header 1`: skip header

### Command
```python
python DataProcess.py -task 'dsplit' -infile [InputFile] -outfile [OutputFile].train,[OutputFile].test -target 0 -sep '::' -ratio 0.8:0.2:0.5 -header 1
```

## Output

**[OutputFile].train**
```csv
9::userA::movieA::5
4::userA::movieB::10
5::userB::movieB::3
4::userC::movieA::8
8::userC::movieC::11
3::userD::movieA::2
7::userD::movieC::11
```
**[OutputFile].test**
```csv
4::userB::movieC::8
```