# :beers: Multilingual BEIR datasets

Eversince the release of the BEIR benchmark, we are expanding publicly available datasets in different languages. We focus on the monolingual (i.e. queries and documents in the same language) evaluation of different datasets. 

We convert these existing datasets into the BEIR format and host them publicly on our platform:
- [Mr. TyDi](https://github.com/castorini/mr.tydi) is a multi-lingual benchmark dataset built on [TyDi-QA](https://arxiv.org/abs/2003.05002), covering eleven typologically diverse languages. 
- [mMARCO](https://github.com/unicamp-dl/mMARCO) is a multilingual version of the MS MARCO passage ranking dataset across 14 languages.
- [GermanQuAD](https://deepset.ai/germanquad) is a German dataset constructed similar to the English SQuAD dataset with the German Wikipedia.
- [ViHealthQA](https://arxiv.org/abs/2206.09600) is a Vietnamese dataset constructed using questions from health-interested users asked on health websites and answers from highly qualified experts.


## :beers: Multilingual Datasets

| Language | Dataset   | Website| BEIR-Name | Type | Queries  | Corpus | Rel D/Q | Down-load | md5 |
| -------- |  -------- | -----| ---------| -------- | ----------- | ---------| ---------| :----------: | :------:|
|  Vietnamese | ViHealthQA | [Homepage](https://arxiv.org/abs/2206.09600) | ``vihealthqa``| ``train``<br>``dev``<br>``test``| 2,013  |  10K  |  2.5 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/vihealthqa.zip)  | ``7685a360a837934624a8018d826c383f`` |
|  German  | GermanQuAD | [Homepage](https://deepset.ai/germanquad) | ``germanquad``| ``test``| 2,044  |  2.80M  |  1.0 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/germanquad.zip)  | ``95a581c3162d10915a418609bcce851b`` |
|  Arabic    | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/arabic``| ``train``<br>``dev``<br>``test``| 1,081  | 2.1M  |  1.2 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |
|  Bengali   | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/bengali``| ``train``<br>``dev``<br>``test``| 111  |  304K  |  1.2 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |
|  Finnish   | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/finnish``| ``train``<br>``dev``<br>``test``| 1,254 |  1.9M  |  1.2 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |
|Indonesian  | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/indonesian``| ``train``<br>``dev``<br>``test``| 829  |  1.47M  |  1.2 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |
| Japanese   | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/japanese``| ``train``<br>``dev``<br>``test``| 720  |  7M  |  1.3 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |
|  Korean    | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/korean`` | ``train``<br>``dev``<br>``test``| 421  |  1.5M  |  1.2 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |
|  Russian   | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/russian``| ``train``<br>``dev``<br>``test``| 995  |  9.6M  |  1.2 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |
|  Swahili  | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/swahili``| ``train``<br>``dev``<br>``test``| 670  |  136K  |  1.1 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |
|  Telugu  | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/telugu``| ``train``<br>``dev``<br>``test``| 646  |  548K  |  1.0 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |
|  Thai  | Mr.TyDI | [Homepage](https://github.com/castorini/mr.tydi) | ``mrtydi/thai``| ``train``<br>``dev``<br>``test``| 1,190  | 568K  |  1.1 |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mrtydi.zip)  | ``17072d0e1610bd8461d962b8ac560fc5`` |


## :beers: Translated (Multilingual) Datasets

| Language | Dataset   | Website| BEIR-Name | Type | Queries  | Corpus | Rel D/Q | Down-load | md5 |
| -------- |  -------- | -----| ---------| -------- | ----------- | ---------| ---------| :----------: | :------:|
| Spanish  | mMARCO    | [Homepage](https://github.com/unicamp-dl/mMARCO) | ``mmarco/spanish``| ``train``<br>``dev`` | 6,980 |  8.84M  |  1.1   |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mmarco.zip)  | ``b727dbec65315a76bceaff56ad77d2c7`` |
| French  | mMARCO    | [Homepage](https://github.com/unicamp-dl/mMARCO) | ``mmarco/french``| ``train``<br>``dev`` | 6,980 |  8.84M  |  1.1   |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mmarco.zip)  | ``b727dbec65315a76bceaff56ad77d2c7`` |
| Portuguese  | mMARCO    | [Homepage](https://github.com/unicamp-dl/mMARCO) | ``mmarco/portuguese``| ``train``<br>``dev`` | 6,980 |  8.84M  |  1.1   |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mmarco.zip)  | ``b727dbec65315a76bceaff56ad77d2c7`` |
| Italian  | mMARCO    | [Homepage](https://github.com/unicamp-dl/mMARCO) | ``mmarco/italian``| ``train``<br>``dev`` | 6,980 |  8.84M  |  1.1   |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mmarco.zip)  | ``b727dbec65315a76bceaff56ad77d2c7`` |
| Indonesian  | mMARCO    | [Homepage](https://github.com/unicamp-dl/mMARCO) | ``mmarco/indonesian``| ``train``<br>``dev`` | 6,980 |  8.84M  |  1.1   |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mmarco.zip)  | ``b727dbec65315a76bceaff56ad77d2c7`` |
| German  | mMARCO    | [Homepage](https://github.com/unicamp-dl/mMARCO) | ``mmarco/german``| ``train``<br>``dev`` | 6,980 |  8.84M  |  1.1   |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mmarco.zip)  | ``b727dbec65315a76bceaff56ad77d2c7`` |
| Russian  | mMARCO    | [Homepage](https://github.com/unicamp-dl/mMARCO) | ``mmarco/russian``| ``train``<br>``dev`` | 6,980 |  8.84M  |  1.1   |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mmarco.zip)  | ``b727dbec65315a76bceaff56ad77d2c7`` |
| Chinese  | mMARCO    | [Homepage](https://github.com/unicamp-dl/mMARCO) | ``mmarco/chinese``| ``train``<br>``dev`` | 6,980 |  8.84M  |  1.1   |  [Link](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/mmarco.zip)  | ``b727dbec65315a76bceaff56ad77d2c7`` |

