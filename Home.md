This is a description of the data files used in this project.

__Engineering CLA+ data.csv__  
This is the all the information, including CLA scores, subscores, and answers for consenting engineering students that wrote the CLA.  
Columns used in the code:
<table>
<tr>
<td>studentid</td>
<td>year</td>
<td>score_total</td>
<td>semester</td>
<td>plan</td>
<td>course</td>
</tr>
</table>

A column of the student's discipline was added after merging with the follow file:

__Engineering Student Info.csv__  
Engineering student numbers and their disciplines. Need ```studentid``` and ```year``` columns to merge with _Engineering CLA+ Data_ to separate engineering students into their disciplines.