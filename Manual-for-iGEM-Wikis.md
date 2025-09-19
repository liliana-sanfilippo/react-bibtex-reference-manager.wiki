## Install the package 

Depending on your package manager, run one of the following command in your wiki project folder: 

```bash
yarn add @liliana-sanfilippo/react-bibtex-reference-manager
```

```bash
npm install @liliana-sanfilippo/react-bibtex-reference-manager
```


## Getting your BibTeX ready

If you do not know what the BibTeX format is I recommend reading the [Wikipedia page](https://en.wikipedia.org/wiki/BibTeX) now. 

Many websites allow to export citations as BibTex and many managers such as Zotero as well. In a pinch, ChatGPT can usually reliably generate BibTeX references from other reference types. But be careful with that. 

### Tidy!

To ensure it can be properly parsed, please tidy your BibTeX first. 
The following tool tidies the BibTeX exactly as needed for the parsing: [https://liliana-sanfilippo.github.io/bibtex-tidy/index.html](https://liliana-sanfilippo.github.io/bibtex-tidy/index.html?).
There are no options unlike in the [original tool](https://flamingtempura.github.io/bibtex-tidy/index.html) to make it as non-confusing as possible. 

It ensures all values are enclosed with braces and that the abstracts are removed, because they just clutter. 
Before:
```bibtex 
@Book{sweig42,
  Author =	 { Stefa{n} Sweig },
  title =	 { The impossible book },
  publisher =	 { Dead Poet Society},
  year =	 1942,
  abstract = {Abstract},
  month =        mar
}
``` 
After: 
```bibtex 
@Book{sweig42,
	Author       = {Stefa{n} Sweig},
	title        = {The impossible book},
	publisher    = {Dead Poet Society},
	year         = {1942},
	month        = {mar}
}
``` 

## Create a file that the manager can use

While it is [possible to load the BibTeX files asynchronously from the public folder](https://github.com/liliana-sanfilippo/react-bibtex-reference-generator/wiki/Manual#importing-bibtex) we will not do that because most React Wiki pages do not even have a public folder. 
We will do it simple: 

We will declare the whole collection BibTeX references we want to use on a page as one string and give that String to the manager. 

### Create a TypeScript file

We will call our file `examplebib.ts` (as in the demo). Put it somewhere in your project. Preferably a folder where all the reference files will be. 

### Declare the variable

We will call the variable `bibts` here. Better name it after whatever section or page the references are for. 

```typescript
export const bibts = ...
```
or 
```typescript
export const bibts: string = ...
```
Both should work. 
It is crucial that it says **export** const. 

Then, we will use this specific type of quotations which also serve as accents on German keyboards:  ``` `  `  ```
Leading to a file such as this: 
```typescript
export const bibts =
    `@article{koirala_conserved_2019,
title = {A conserved {RNA} structural motif for organizing topology within picornaviral internal ribosome entry sites},
volume = {10},
url = {https://www.nature.com/articles/s41467-019-11585-z},
doi = {10.1038/s41467-019-11585-z},
number = {1},
journal = {Nature Communications},
author = {Koirala, Deepak and Shao, Yaming and Koldobskaya, Yelena and Fuller, James R. and Watkins, Andrew M. and Shelke, Sandip A. and Pilipenko, Evgeny V. and Das,Rhiju and Rice, Phoebe A. and Piccirilli, Joseph A.},
month = {aug},
year = {2019},
pages = {3629},
}
@article{chen_noninvasively_2021,
title = {Noninvasively immunogenic sonodynamic therapy with manganese protoporphyrin liposomes against triple-negative breast cancer},
volume = {269},
issn = {0142-9612},
url = {https://www.sciencedirect.com/science/article/pii/S0142961220308863},
doi = {https://doi.org/10.1016/j.biomaterials.2020.120639},
journal = {Biomaterials},
month = {Dec},
number = {2},
author = {Chen, Huaqing and Liu, Lanlan and Ma, Aiqing and Yin, Ting and Chen, Ze and Liang, Ruijing and Qiu, Yuzhi and Zheng, Mingbin and Cai, Lintao},
year = {2021},
keywords = {Deep penetration, Immunogenic cell death, Manganese protoporphyrin, Noninvasive therapy, Sonodynamic therapy},
pages = {120639},
}
`
```

Please note that there are **no** commas separating the BibteX references. 


## Using it on a page

Assuming we have a page file of the following structure: 

```typescript 
export default function Page() {
  return (
     SOME HTML OR JSX CODE
  );
};
```


