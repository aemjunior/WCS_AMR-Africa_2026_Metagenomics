
## Prepare kraken2 database
```
# First let’s create a directory to store our databases
mkdir -p ~/course/cp8/databases/kraken2_8gb
# Next we will decompress the kraken2 database into the path we created above

tar -xvzf ~/course/cp8/databases/kraken2/k2_standard_08gb_20240112.tar.gz -C ~/course/cp8/databases/kraken2_8gb/
```
\*This step takes a bit of time and should be done the day before (or overnight).

## Perform taxonomic classification using kraken2
Now let’s activate the environment with the tools that we will need to use for this section.
```
conda activate classify
# create directory for kraken2 output
mkdir -p ~/course/cp8/kraken2

krak=~/course/cp8/kraken2


# set threads
threads=4

# set path to kraken2 database and clean_reads directory

db=~/course/cp8/databases/kraken2_8gb/
clean_reads=~/course/cp8/clean_reads


# execute kraken2
for fq in $(find $hocort -name "*R1.fq.gz"); do
	sampleid=$(basename -s ".R1.fq.gz" $fq)
	read1=$(find $hocort -name "${sampleid}*R1*f*q.gz")
	read2=$(find $hocort -name "${sampleid}*R2*f*q.gz")


	kraken2 --db "$db" --threads $threads --quick --paired \
		--output $krak/${sampleid}.kraken \
		--report $krak/${sampleid}.kraken.report \
		--memory-mapping $read1 $read2 \
		--gzip-compressed \
		--unclassified-out $krak/${sampleid}#_unclassified.fq >> $krak/krak.log
done
```

## Getting relative abundances
For this exercise we will be using a tool called bracken. Bracken computes the genus/species level abundance estimates based on DNA sequences from a metagenomic sample using taxonomic annotations assigned by kraken.

```
brak=~/course/cp8/bracken
mkdir -p $brak


for file in $(find $krak -name "*kraken.report"); do 
	sampleid=$(basename -s ".kraken.report" $file)
	bracken -d "$db" -i $file -o $brak/${sampleid}.bracken.report -w ${sampleid}.bracken_species.report
done
```

## Visualize the taxonomic classification results
For easy visualization/ summarization of the bracken output, we will use 2 approaches:
1. multiqc
2. krona

```
krona=~/course/cp8/krona
mkdir -p $krona


## ****** Participants working directly from the server can skip this step ******** ##
# Download and unpack the taxonomy data
copath=$(conda info --base)

cd $copath/envs/classify/opt/krona/taxonomy
wget -c ftp://ftp.ncbi.nih.gov/pub/taxonomy/taxdump.tar.gz

# prepare/build the tax data
ktUpdateTaxonomy.sh --only-build

## ******************************************************************************** ##

cd ~/course/cp8

ktImportTaxonomy -t 5 -m 3 -o $krona/grouped.krona.html $brak
conda deactivate
```

# **AMR profiling**<a name='amrprofiling'></a>
We can determine the resistome of each metagenomic sample by either directly mapping/aligning cleaned reads to an AMR database, or using metagenomic assemblies. In this section, we will explore the read-based mapping option using `kma` and the `resfinder` database. 

`kma` should already be available in your path, and can verify this by using any of the following command(s):
```
kma -v
which kma
```
You should either get the version of kma or the path to kma executable binary.

```
# set threads
threads=4



# path to resfinder db
res_db=~/course/cp6/resfinder_db
kma_out=~/course/cp8/resistance


mkdir -p $kma_out


# Now let’s run kma

for fq in $(find $hocort -name "*R1.fq.gz"); do
	sampleid=$(basename -s ".R1.fq.gz" $fq)
	read1=$(find $hocort -name "${sampleid}*R1*f*q.gz")
	read2=$(find $hocort -name "${sampleid}*R2*f*q.gz")


	kma -mem_mode -ef -cge -nf -vcf -t $threads -ipe $read1 $read2 -t_db $res_db/all -o $kma_out/amr -1t1
done
```

**Output files**:

For downstream analysis, the following output files can be used e.g. in R, as input for differential abundance analysis, generation of graphs and other analyses.
1. amr.mapstat
2. Amr.res
3. amr.vcf.gz

# Hostile pipeline
```
cd /home/data/data/
git clone https://github.com/bede/hostile.git
cd hostile
conda env create -y -f environment.yml
conda activate hostile
pip install --editable '.[dev]'
pytest
pre-commit install
```
Run this before Stanford's talk on metagenomics:
Then copy the `human-t2t-hla.tar` file to `/root/.local/share/hostile` to make sure the database is there, and we don't have to rely on it being downloaded for each individual participant.
