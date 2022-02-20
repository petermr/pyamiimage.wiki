Welcome to the pyamiimage wiki!

# Inspiration
We had an idea a few months back - we should try to build an automated tool that could extract semantic data from an image. An example of the is given as follows:

Image:
![Screenshot from 2022-02-20 23-47-54](https://user-images.githubusercontent.com/45652303/154857646-01830e87-a8ec-48d9-aa30-508568751c37.png)

```
.reaction
{
Reactants: {Diene, Dienophile};
Products: {endo product};
Temperature: {423};
Time: {15hrs}
Pressure: {?}
Catalysts: {o-xylene};
Reversible: {False};
Exothermic: {?};
}
```
We started out on a specific use case: extracting biosynthetic pathways -- which is like a series of reactions to form different products. We are looking at terpene synthase pathways - biosynthetic pathways in plants that synthesize terpenes. Terpenes are the aromatic compounds found in aromatic plants such as tea, citrus, grapes. These are the compounds that lend such plants with their specific aromas. 

Terpenes are synthesized in the plant leaves, flowers and fruits using various terpene synthase pathways. There are two known pathways: The MVA pathway and the MEP pathway, both lead to the same isomeric product: IPP and DMAPP. These compounds are the root of all terpenes. So, we'll start with a diagram such as this: 


![image](https://user-images.githubusercontent.com/45652303/154858494-cd85f23a-aaa6-400a-9218-d23e2c14cad1.png)


And extract all the relevant pathway information from this image. 