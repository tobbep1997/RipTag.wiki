HUDReader
Keywords

i	:	Init
pp	:	Pivotpoint
b	:	Button / No Button
text	:	Text displayed
f	:	font type
c	: 	color of text
r,g,b,a	:	indicates start of red, green, blue and alpha input
texture :	name of texture to be used
p,u,h	:	indicates start of pressed, unpressed and hover texture names


Nedan kommer en förklaring på allt som händer i filen. Observera att i den riktiga filen ska det inte vara några radavstånd. För att förminska förvirring finns det en “RawFile” del längst ner i dokumentet som visar exakt hur filen ska se ut. 

--------------------------------------------------------------------------------------------------------------------------

Exempelfil

2			:	2 element att ladda in

1			:	element av typ 1 (cirkel)

i			:	nästa rad innehåller init data

0.2,0.5;2.0,2.0;0.5	:	position;size;radie (om typen är 1)

pp			:	nästa rad innehåller pivotpoint data

0			:	pivotpoint typ 0 (center)

b			: 	nästa rad innehåller knappdata

1			:	detta element är en knapp (annars -1)

text			:	nästa rad innehåller text som ska visas på elementet.

One			:	detta element kommer visa “One” som text

f			:	nästa rad innehåller fontdata.

consolas16		: 	fonten är consolas16

c			:	nästa rad innehåller färgdata för texten

r000.0g00.00b255.0a0.500	:	255 blå med 50% alfa (Viktigt att det 5-siffriga formatet följs)

texture			:	nästa rad innehåller texture data

pPIRASRUM,uDAB,hPIRASRUM	:	Namn på pressed, unpressed och hover textures

0			:	nytt element med typen 0 (Quad)
i
0.5,0.5;2.0,2.0		:	OBSERVERA: Ingen radie här då det är en quad
Osv . . .



--------------------------------------------------------------------------------------------------------------------------

RawFile
3
1
i
0.2,0.5;2.0,2.0;0.5
pp
0
b
1
text
One
f
consolas16
c
r000.0g00.00b255.0a0.500
texture
pPIRASRUM,uDAB,hPIRASRUM
0
i
0.5,0.5;2.0,2.0
pp
0
b
1
text
Two
f
consolas16
c
r255.0g0.000b0.000a1.000
texture
pSPHERE,uSPHERE,hPIRASRUM
--------------------------------------------------------------------------------------------------------------------------