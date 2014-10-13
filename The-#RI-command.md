### The #RI command
Calling the **Read Information** command :
 
`\#RI`

returns

`!RI Station:SSSS DasNo:NNN Integration:IIII I1:AAAA I2:BBBB I3:CCCC I4:DDDD XXXXXXX YYYYYYY ZZZZZZZZZZ`

where 

SSSS : station number  
NNN : DAS number  
IIII : integration period in seconds  
AAAA : sensor number on channel 1  
BBBB : sensor number on channel 2  
CCCC : sensor number on channel 3  
DDDD : sensor number on channel 4  
XXXXXXX : used memory in bytes  
YYYYYYY : total memory in bytes (3997696 on a nanoDAS)  
ZZZZZZZZZZ : DAS time (in seconds since epoch) when #RI is called  

#### Example :  

`\#RI  `
`!RI Station:1081 DasNo:001 Integration:0060 I1:0000 I2:2222 I3:3333 I4:4444 2502978 3997696 1413225120  `
