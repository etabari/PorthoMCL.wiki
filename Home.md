#Introduction

PorthoMCL is a parallel implementation of OrthoMCL.


We have reimplemented the sections of OrthoMCL that rely on databases. This way, OrthoMCL could be ran in parallel for a large number of genomes.

PorthoMCL is much faster and scalable than OrthoMCL.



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
