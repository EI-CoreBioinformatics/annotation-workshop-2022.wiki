# Annotation Web Apollo browser

### Access the Web Apollo browser - [click here](https://apollo.earlham.ac.uk/Genome_Annotation_Workshop)

### Example region A (reference annotation + transcript assemblies) - [click here](https://apollo.earlham.ac.uk/Genome_Annotation_Workshop/jbrowse/?loc=Chr3%3A1048923..1127525&tracks=DNA%2CAnnotations%2Cregion%2CAthaliana_447_Araport11%2Cscallop_SRR5956436.transcripts%2Cstringtie_SRR5956436.transcripts%2Cscallop_SRR5956440.transcripts%2Cstringtie_SRR5956440.transcripts%2Cscallop_SRR5956444.transcripts%2Cstringtie_SRR5956444.transcripts&highlight=)
 
 

### Example region A (reference annotation + predicted genes) - [click here](https://apollo.earlham.ac.uk/Genome_Annotation_Workshop/jbrowse/?loc=Chr3%3A1050391..1128224&tracks=DNA%2CAnnotations%2Cregion%2CAthaliana_447_Araport11%2CMinos_list_A%2CEVM-Mikado%2CBraker%2CMaker%2Cfunannotate%2CBrapaFPsc.liftoff%2CCgrandiflora.liftoff%2CCrubella.liftoff%2Creat_xspecies_wport_wex_wutr.loci%2Creat_mikado_all.loci.str-sca&highlight=)


# Prepare files for loading to the Web Apollo browser

## Before you begin

For both Mikado and Minos commands below, please make sure we change **user_run=trainga1_run1** to your username and a new run name for each run you carry out. 

For example, if your username is **trainga25** and the run is **run3**, please change **user_run=trainga1_run1** to **user_run=trainga25_run3** for both commands below.

Password will be provided during the training session.

## Mikado output
```console
# From your Mikado output directory

cd mikado_output
user_run=trainga1_run1 && scp mikado.loci.gff3 train@10.0.152.185:/home/train/Annotation_workshop/WebApollo/Mikado/${user_run}.mikado.loci.gff3
...
...(after entering the password, you should see similar as below)
...
train@10.0.152.185's password:
mikado.loci.gff3                                100%  327KB 326.9KB/s   00:00 
```

## Minos output
```console
# From your Minos output directory

cd minos_output/results
user_run=traina1_run1 && scp ARATH3702_EIv1.0.release.browser.gff3  train@10.0.152.185:/home/train/Annotation_workshop/WebApollo/Minos/${user_run}.ARATH3702_EIv1.0.release.browser.gff3
...
...(after entering the password, you should see similar as below)
...
train@10.0.152.185's password:
ARATH3702_EIv1.0.release.browser.gff3           100%  396KB 396.0KB/s   00:00 
```
 