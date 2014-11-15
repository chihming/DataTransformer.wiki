### Input

Rating data **[TrainFile]**
```csv
rating::user::movie::position
9::userA::movieA::5
4::userA::movieB::10
5::userB::movieB::3
4::userC::movieA::8
8::userC::movieC::11
3::userD::movieA::2
```

Rating data **[TestFile]**
```csv
rating::user::movie::position
4::userB::movieC::8
7::userD::movieC::11
```

Movie info **[RelationData]**
```csv
Movie::Genre
movieA::Comedy|Drama
movieB::Action|Comedy|Drama
movieC::Action|Comedy|Drama
```

### Instructions:
* `-task 'data2rel'`: convert data to libFM relational format
* `-infile [InputFile].train,[InputFile].test`: train/test file names, split by ','
* `-target w`: get column w as mapping data
* `-relfile [RelationFile]`: relational data file name (must be unique data)
* `-rtarget 0`: get column 0 as mapping target
* `-outfile [OutputFile]`: output file name (automatically get [OutputFile]/[OutputFile].train/[OutputFile].test)
* `-cat 1,2`: categorical encoding on columns 1,2 of relational data
* `-sep '::'`: split train/test data by '::'
* `-rsep '::'`: split relational data by '::'
* `-msep '|'`: split multi-labeled features by '|'
* `-header 1`: skip header

### Command 
```python
python DataEncode.py -task 'data2rel' -infile [InputFile].train,[InputFile].test -sep '::' -target 2 -relfile [RelationFile] -rsep '::' -rtarget 0 -ofile [Outputfile] -cat 0,1 -msep '|' -head 1
```

### Output

Encoded data **[Outputfile]**
```csv
0 0:1 3:0.5 5:0.5
0 1:1 4:0.33 3:0.33 6:0.33
0 2:1 4:0.33 3:0.33 6:0.33
```
Mapping data **[Outputfile].train**
```csv
0
1
1
0
2
0
```
Mapping data **[Outputfile].test**
```csv
2
2
```