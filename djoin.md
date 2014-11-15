### Input

Rating data **[InputFile]**
```csv
9::userA::movieA::5
4::userA::movieB::10
5::userB::movieB::3
4::userC::movieA::8
3::userD::movieA::2
```

Movie info **[RelationFile]**
```csv
Movie::Genre
movieA::Comedy|Drama
movieB::Action|Comedy|Drama
```

### Command
```python
python DataProcess.py -task 'djoin' -infile [InputFile] -relfile [RelationFile] -sep '::' -rsep '::'-outfile [OutputFile] -join 2:0
```

### Output

**[OutputFile]**
```csv
9::userA::movieA::5::Comedy|Drama
4::userA::movieB::10::Action|Comedy|Drama
5::userB::movieB::3::Action|Comedy|Drama
4::userC::movieA::8::Comedy|Drama
3::userD::movieA::2::Comedy|Drama
```
