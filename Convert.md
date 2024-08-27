
# Set text before and after

| Data in | Data out | <b>Main</b>    |
| --- | --- | --- |
| Sample data 1<br>Sample data 2    | Console.WriteLine("Sample data 1");<br>Console.WriteLine("Sample data 2");    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/01TextBeforeAndAfter.png)    |
***

# Replace data
| Data in | Data out | <b>Main</b>      |
| --- | --- | --- |
| Sample data 1<br>Sample data 2    | Sample Row 1<br>Sample Row 2                                            | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/02ReplaceData.png)    |

# Trim
| Data in | Data out | <b>Main</b>     |
| --- | --- | --- |
| Sample data 1<br>Sample data 2    | ple Row 1<br>ple Row 2    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/03Trim.png)    |

# Flip text around
| Data in | Data out | <b>Main</b>      |
| --- | --- | --- |
| Sample data 1<br>Sample data 2    | 1 data Sample<br>2 data Sample    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/04FlipTextAround.png)    |

# Flip text around, Remove text from row and replace with new text.
| Data in | Data out | <b>Main</b>     |
| --- | --- | --- |
| a=b;<br>aa=bb;    | b=a;<br>bb=aa;    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/05FlitTextChangRowEnd.png)    |

# Get sub string form text.
| Data in | Data out | <b>SubString</b>     |
| --- | --- | --- |
| private void update {get;set}<br>private void upgrade {get;set}    | update<br>upgrade    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/06GetSubStringFromText.png)    |

# Get sub string form text, and set pre and rear text.
| Data in | Data out | <b>SubString</b>     |
| --- | --- | --- |
| Sample data 1<br>Sample data 2    | "data 1";<br>"data 2";    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/07GetSubStringAndSetPreAndRear.png)    |

# Sub string set Upper Case / LoverCase.
| Data in | Data out | <b>SubString</b>     |<b>Case</b>  |
| --- | --- | --- | --- |
| Sample data 1<br>Sample data 2    | "Data 1";<br>"Data 2";    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/07GetSubStringAndSetPreAndRear.png)|![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/08GetSubStringCase.png)    |

# Clip text, from start to match and from match to end of line.
| Data in | Data out | <b>Clip</b>     |
| --- | --- | --- |
| Sample data 1<br>Sample data 2    | data<br>data    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/09ClipText.png)|

# Clip text out
| Data in | Data out | <b>Clip</b>     |
| --- | --- | --- |
| Console.WriteLine("Sample data 1");<br>Console.WriteLine("Sample data 2");    | Console.Write("Sample 1");<br>Console.Write("Sample 2");    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/10ClipTextOut.png)|

# Clip text out, From and to text.
| Data in | Data out | <b>Clip</b>     |
| --- | --- | --- |
| Console.WriteLine("Sample data 1");<br>Console.WriteLine("Sample data 2");    | "Sample data 1"<br>"Sample data 2"    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/11ClipFromToText.png)|

# Select only rows containing.
This is an example, can be combined with all other filters.
| Data in | Data out | <b>Miscellaneous</b>     | <b>Miscellaneous</b> |
| --- | --- | --- | --- |
| Sample data 1<br>Sample data 2    | Console.WriteLine("Sample data 1");<br>Sample data 2    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/12SelectOnlyRowsContaining.png)|Example<br>![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/01TextBeforeAndAfter.png)|

# Select only rows containing.
This is an example, can be combined with all other filters.
| Data in | Data out | <b>Miscellaneous</b>     | <b>Miscellaneous</b> |
| --- | --- | --- | --- |
| Sample data 1<br>Sample data 2    | Console.WriteLine("Sample data 1");    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/13SelectOnlyRowsContainingIgnoreOtherRows.png)|Example<br>![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/01TextBeforeAndAfter.png)|

# Sum all numbers in the rows
| Data in | Data out | <b>Miscellaneous</b>     |
| --- | --- | --- |
| Sample data 1<br>Sample data 2<br>    | Sample data 1<br>Sample data 2<br>Total : 3,00    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/14SumNumbersInRows.png)|

# Sum all numbers in the rows
| Data in | Data out | <b>Miscellaneous</b>     |
| --- | --- | --- |
| Sample data     | Sample data 1<br>Sample data 2<br>Sample data 3<br>Sample data 4<br>Sample data 5<br>Sample data 6<br>Sample data 7<br>Sample data 8<br>Sample data 9<br>Sample data 10    | ![](https://github.com/HBBStar95/HBBConverter/blob/main/Wiki/15InsertConsecutiveNoAfter.png)|



