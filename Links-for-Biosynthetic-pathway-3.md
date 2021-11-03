## Image: biosynth_path_3.png
![](https://github.com/petermr/pyamiimage/blob/main/test/resources/biosynth_path_3.png)

On running Tesseract on the above image, we can extract words from the image.
Using the location of the words, we run heuristics to generate phrases. 

From the above image, we generate the following phrases.

```
Straight chain ester biosynthesis from fatty acids  
Compounds  
linoleic acid  
13 hydroperoxide linoleic acid  
hex-3-enal  
hex-2-enal  
hex-3-enoic acid  
hex-3-enol  
hex-3-enyl acetate  
Enzyme  
lipoxygenase  
EC 1.13.11.12  
hydroperoxide lyase  
[CYT P450 74B]  
hydroperoxide isomerase  
EC 4.2.1.92  
aldehyde dehydrogenase  
EC 1.2.1.3  
alcohol dehydrogenase  
EC 1.1.1.1  
alcohol acyl transferase  
EC 2.3.1.84  
ESTs  
(41,34,17,165)  
(4,1,3,29)  
(3,1,2,9)  
(27,10,17,143)  
(37,19,18,153)  
(3,1,2,10)  
```
Using the phrases, we generate links to Wikidata, KEGG and PubChem.
We ignore the ESTs, and focus on the substrate and enzymes.

### Wikidata
[Linoleic acid](https://www.wikidata.org/wiki/Q407426)  
[13 hydroperoxide linoleic acid]  
[Hex-3-enal]  
[Hex-2-enal]  
[hex-3-enoic acid](https://www.wikidata.org/wiki/Q27121592)  
[Hex-3-enol]  
[hex-3-enyl acetate](https://www.wikidata.org/wiki/Q81984400)  
  
[Lipoxygenase](https://www.wikidata.org/wiki/Q1827455)  
[EC 1.13.11.12]  
[hydroperoxide lyase](https://www.wikidata.org/wiki/Q48840062)  
[CYT P450 74B]  
[hydroperoxide isomerase]  
[EC 4.2.1.92]  
[aldehyde dehydrogenase](https://www.wikidata.org/wiki/Q1116043)  
[EC 1.2.1.3]  
[alcohol dehydrogenase](https://www.wikidata.org/wiki/Q410754)  
[EC 1.1.1.1]  
[alcohol acyl transferase]  
[EC 2.3.1.84]  

### KEGG

[Linoleic acid](https://www.genome.jp/entry/C01595)  
[13 hydroperoxide linoleic acid] 
[Hex-3-enal]  
[Hex-2-enal]  
[hex-3-enoic acid]  
[Hex-3-enol]  
[hex-3-enyl acetate]  

[Lipoxygenase](https://www.genome.jp/entry/1.13.11.12)  
[EC 1.13.11.12](https://www.genome.jp/entry/1.13.11.12)  
[hydroperoxide lyase](https://www.genome.jp/entry/K10528)  
[CYT P450 74B]()  
[hydroperoxide isomerase](https://www.genome.jp/entry/4.2.1.92)  
[EC 4.2.1.92](https://www.genome.jp/entry/4.2.1.92)  
[aldehyde dehydrogenase](https://www.genome.jp/entry/1.2.1.3)  
[EC 1.2.1.3](https://www.genome.jp/entry/1.2.1.3)  
[alcohol dehydrogenase](https://www.genome.jp/entry/1.1.1.1)  
[EC 1.1.1.1](https://www.genome.jp/entry/1.1.1.1)  
[alcohol acyl transferase](https://www.genome.jp/entry/2.3.1.84)  
[EC 2.3.1.84](https://www.genome.jp/entry/2.3.1.84)  

### PubChem

[Linoleic acid](https://pubchem.ncbi.nlm.nih.gov/compound/5280450)  
[13 hydroperoxide linoleic acid](https://pubchem.ncbi.nlm.nih.gov/compound/5280720)  
[Hex-3-enal](https://pubchem.ncbi.nlm.nih.gov/compound/23234)  
[Hex-2-enal](https://pubchem.ncbi.nlm.nih.gov/compound/10460)  
[hex-3-enoic acid](https://pubchem.ncbi.nlm.nih.gov/compound/20200)  
[Hex-3-enol](https://pubchem.ncbi.nlm.nih.gov/compound/5281167)  
[hex-3-enyl acetate](https://pubchem.ncbi.nlm.nih.gov/compound/15574)  

[Lipoxygenase]  
[EC 1.13.11.12]  
[hydroperoxide lyase]  
[CYT P450 74B]  
[hydroperoxide isomerase]  
[EC 4.2.1.92]  
[aldehyde dehydrogenase]  
[EC 1.2.1.3]  
[alcohol dehydrogenase]  
[EC 1.1.1.1]  
[alcohol acyl transferase]  
[EC 2.3.1.84]  