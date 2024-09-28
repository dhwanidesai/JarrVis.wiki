# Introduction
Soto et al. analyzed 54 Metagenomes from sea water samples collected off various stations in the Scotian Shelf ans Slope in the Northwest Atlantic Ocean. The stations covered two spatially distinct regions, viz. Coastal (near the coast of Nova Scotia) and open Ocean. The main aim of the study was to characterize the cobalamin sources and sinks as a first step in understanding the overall cobalamin dynamics and its impact on productivity. 
A total of 153 MAGs were assembled from the metagenomes. The MAGs were divided into Cobalamin Consumers, Remodelers or Producers based on the relative abundance/absence of a set of Cobalamin metabolism genes. The genes were annotated using a combination of the COG database and HMM profiles of certain genes which were not covered in COG.

For visualization with JarrVis the top 15 most complete and least redundant MAGs from each group, i.e Cobalamin consumers, producers and remodellers, were selected. Here we used JarrVis to visualize the taxonomic diversity of these three groups of organisms and their relative contributions to the genes involved in the Cobalamin biosysthesis, consumption and remodelling pathways.

# Preparing the files for input
This example utilizes the Anvi'O protocol for processing metagenomes and assembling MAGs. We used the COG annotations for the genes called from the assembled contigs which were then binned into MAGs. The details of the pipeline used for processing can be found [in this paper by Soto et al., _Environmental Microbiology_, 2023](https://enviromicro-journals.onlinelibrary.wiley.com/doi/full/10.1111/1462-2920.16363) 

### Converting the Anvi'O COG annotation files for MAGs into a table
Anvi'O allows for functional annotations for all the genes in a given MAG to exported as text files.
For example, for the MAG AZCF-Bin_10, the COG annotation file looks like this:
```
gene_callers_id	source	accession	function	e_value
1	COG20_FUNCTION	COG2010	Cytochrome c, mono- and diheme variants (CccA) (PDB:1A2S)	5.1e-59
2	COG20_FUNCTION	COG2931!!!COG4447	Ca2+-binding protein, RTX toxin-related (PDB:1AF0) (PUBMED:15135544)!!!Uncharacterized conserved protein related to plant photosystem II stability/assembly factor (PDB:2XBG)	2.6e-20
4	COG20_FUNCTION	COG3386	Sugar lactone lactonase YvrE (YvrE) (PDB:1E1A)	1.2e-120
6	COG20_FUNCTION	COG0720	6-pyruvoyl-tetrahydropterin synthase (QueD) (PDB:1B66) (PUBMED:14660578;17384645)	2.6e-64
7	COG20_FUNCTION	COG0346	Catechol 2,3-dioxygenase or related enzyme, vicinal oxygen chelate (VOC) family (GloA) (PDB:3R4Q) (PUBMED:11830595)	1.1e-34
8	COG20_FUNCTION	COG3119	Arylsulfatase A or related enzyme, AlkP superfamily (AslA) (PDB:1E1Z)2.1e-125
10	COG20_FUNCTION	COG3119	Arylsulfatase A or related enzyme, AlkP superfamily (AslA) (PDB:1E1Z)1.4e-226
11	COG20_FUNCTION	COG2863	Cytochrome c553 (CytC553) (PDB:6Q2U)	1.9e-08
12	COG20_FUNCTION	COG2863	Cytochrome c553 (CytC553) (PDB:6Q2U)	5.3e-109```
```

We first converted the individual COG annotation files exported from Anvi'O for each of the 153 MAGs into a table using the script `convert_COGAnnots_to_matrix.py` with the following command:

```
python convert_COGAnnots_to_matrix.py --AnvioFunctionFileList FuncFilesList.txt --outFileName COGAnnotation-153Bins-function-table.txt
```