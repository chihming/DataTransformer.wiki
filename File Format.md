### File Format
* **General** data: \<label\>\<sep\>\<label\>\<sep\>\<label\>...

\<sep\>-separated data such as *Comma*-separated columns (.csv). 

```csv
rating,user,movie,time
9,userA,movieA,5
4,userA,movieB,10
5,userB,movieB,3
4,userC,movieA,8
8,userC,movieC,11
3,userD,movieA,2
```
* **Sparse** data: \<target\> \<label\>:\<value\> \<label\>:\<value\> \<label\>:\<value\> ...

note. label here shall be numerical value
```csv
9 1:1 5:1 8:5
4 1:1 6:1 8:10
5 2:1 6:1 8:3
4 3:1 5:1 8:8
8 3:1 7:1 8:11
3 4:1 5:1 8:2
```
* **Relation** data: Please refer to *Steffen Rendle (2013): Scaling Factorization Machines to Relational Data, in Proceedings of the 39th international conference on Very Large Data Bases (VLDB 2013)*
