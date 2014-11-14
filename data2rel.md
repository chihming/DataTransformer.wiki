Given an **[TrainFile]** and **[TestFile]** with corresponding profile (feature) data **[RelationData]**:

**[TrainFile]**
```csv
9::userA::movieA::5
4::userA::movieB::10
5::userB::movieB::3
4::userC::movieA::8
8::userC::movieC::11
3::userD::movieA::2
```
**[TestFile]**
```csv
4::userB::movieC::8
7::userD::movieC::11
```

Movie info **[RelationData]**
```csv
rating::user::item::age::Genre
9::userA::itemA::18::Comedy|Drama
4::userA::itemB::18::Action|Comedy|Drama
5::userB::itemB::29::Action|Comedy|Drama
```

### Supported Instructions:
* `-task 'data2rel'`: convert data to libFM relational format
* `-infile [InputFile].train,[InputFile].test`: train/test file names, split by ','
* `-target 0`: get column 0 as mapping data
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
python DataEncode.py -task 'data2rel' -infile [InputFile].train,[InputFile].test -sep '::' -target 0 -relfile [RelationFile] -rsep '::' -rtarget 0 -ofile [Outputfile] -cat 1,2 -msep '|' -head 1
```

We get one **[Outputfile]** encoded file:
```csv
0 0:1 4:0.5 5:0.5
0 1:1 6:0.33 4:0.33 5:0.33
0 2:1 7:1
0 3:1 4:1
```
One **[Outputfile].train** file:
```csv
0
1
1
0
2
0
```
One **[Outputfile].test** file:
```csv
2
2
```