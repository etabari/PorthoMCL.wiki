## Speed

PorthoMCL is much faster than OrthoMCL. 

To compare the computational efficiency of PorthoMCL against OrthoMCL, we applied the two programs to 10, 50, 100 and 500 randomly selected bacterial genomes. As OrthoMCL was not implemented for parallel computing, we ran both programs on a single computing node with four cores and 32GB of RAM to make the comparison fair. PorthoMCL outperformed OrthoMCL in all sizes of datasets in runtime, and it is noteworthy noting that OrthoMCL failed to handle the data size of 500 genomes due to a memory error.



<table >
 <col span=6 >
 <tr>
  <td>Genomes</td>
  <td>Proteins</td>
  <td>BLAST Hits</td>
  <td>OrthoMCL</td>
  <td>PorthoMCL</td>
  <td>Speedup</td>
 </tr>
 <tr>
  <td rowspan=4>10</td>
  <td align=right>19,240 </td>
  <td align=right>298,647 </td>
  <td>0:00:18</td>
  <td>0:00:11</td>
  <td>164%</td>
 </tr>
 <tr>
  <td align=right>29,912 </td>
  <td align=right>637,091 </td>
  <td>0:01:07</td>
  <td>0:00:21</td>
  <td>319%</td>
 </tr>
 <tr>
  <td align=right>30,111 </td>
  <td align=right>656,689 </td>
  <td>0:01:16</td>
  <td>0:00:23</td>
  <td>330%</td>
 </tr>
 <tr>
  <td align=right>32,962</td>
  <td align=right>721,997</td>
  <td>0:01:12</td>
  <td>0:00:24</td>
  <td>300%</td>
 </tr>
 <tr>
  <td rowspan=4>50</td>
  <td align=right>126,020 </td>
  <td align=right>5,771,483 </td>
  <td>0:15:55</td>
  <td>0:05:55</td>
  <td>269%</td>
 </tr>
 <tr>
  <td align=right>127,724 </td>
  <td align=right>6,363,917 </td>
  <td>0:27:53</td>
  <td>0:06:08</td>
  <td>455%</td>
 </tr>
 <tr>
  <td align=right>133,974 </td>
  <td align=right>6,418,035 </td>
  <td>0:08:29</td>
  <td>0:06:15</td>
  <td>136%</td>
 </tr>
 <tr>
  <td align=right>138,258 </td>
  <td align=right>7,008,798 </td>
  <td>0:24:06</td>
  <td>0:06:18</td>
  <td>383%</td>
 </tr>
 <tr>
  <td>100</td>
  <td align=right>252,109 </td>
 <td align=right>18,326,608 </td>
  <td>1:02:58</td>
  <td>0:31:49</td>
  <td>198%</td>
 </tr>
 <tr>
  <td height=23>500</td>
  <td align=right>1,327,716 </td>
  <td align=right>283,850,847 </td>
  <td>-</td>
  <td>17:38:55</td>
  <td>∞</td>
 </tr>
</table>



## OrthoMCL Bug

OrthoMCL's definition for pairs from [their documentation](https://docs.google.com/document/d/1RB-SqCjBmcpNq-YbOYdFxotHGuU7RK_wqxqDAMjyP_w/pub) is as follow:

```
- Input: BLAST results
- QiH(Ax,Ay) iff:
  - Ax != Ay
  - H(Ax,Ay) > Cutoff
  - For all taxa T != A and protein n in T:
     - H(Ax,Ay) >= H(Ax,Tn)
- IP(Ax,Ay) iff:
   - QiH(Ax,Ay) && QiH(Ay,Ax)
 ```

where 

- `Ax`: protein `x` in taxa `A` 
- `Ay`: protein `y` in taxa `A` 
- `QiH(Ax,Ay)`: qualifying in-species hit (single way better hit) (br.csv in our implementation) 

The first condition of `QiH` is `Ax != Ay` which means it should not include self blast hits.
Of course it does not make sense to include `Ax <--> Ax` as a paralog match.

Having said that the SQL command that generates `QiH(Ax,Ay)` is as follows:

```sql
create table BetterHit  as
select s.query_id, s.subject_id,
       s.query_taxon_id as taxon_id,
       s.evalue_exp, s.evalue_mant
from SimilarSequences s, BestInterTaxonScore bis
where s.query_id != s.subject_id  -- HERE THEY HAVE IT
  and s.query_taxon_id = s.subject_taxon_id
  and s.query_id = bis.query_id
  and s.evalue_exp <= -5
  and s.percent_match >= 50
  and (s.evalue_mant < 0.001
       or s.evalue_exp < bis.evalue_exp
       or (s.evalue_exp = bis.evalue_exp and s.evalue_mant <= bis.evalue_mant))
-- . . . or Similarity for a protein with no BestInterTaxonScore
--       (i.e. an intrataxon match for a protein with no intertaxon
--        match in the database)
union
select s.query_id, s.subject_id, s.query_taxon_id as taxon_id, s.evalue_exp, s.evalue_mant
from SimilarSequences s
where s.query_taxon_id = s.subject_taxon_id 
  and s.evalue_exp <= -5
  and s.percent_match >= 50
  and s.query_id in 
     (SELECT distinct ust.query_id
      from UniqSimSeqsQueryId ust
      LEFT OUTER JOIN BestInterTaxonScore bis ON bis.query_id = ust.query_id
      WHERE bis.query_id IS NULL)
```

The second section of the `UNION` is proteins that have no orthologs, 
and just have hits inside the genome (another case of paralogy).
Unfortunately, their sql misses
```sql
s.query_id != s.subject_id 
```
in the where clause.