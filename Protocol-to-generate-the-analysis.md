# Notes about cfDNA and ichorCNA

## Data

Data corresponds to cell-free DNA sequences of breast, liver and healthy samples
from [Snyder et al., 2016](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4715266/#!po=70.8333):

- SRR2130004: breast cancer
- SRR2130011: breast cancer
- SRR2130016: liver cancer
- SRR2130022: liver cancer
- SRR2130032: breast cancer
- SRR2130033: breast cancer
- SRR2130034: liver cancer
- SRR2130043: breast cancer
- SRR2130050: healthy

## Alignment

- Tool: [bwa aln](http://bio-bwa.sourceforge.net/bwa.shtml) && bwa sampe
- Problems encountered: SAM pair end files are retrieved from SRA as SAM with
  equal id and \_1 and \_2. For this study, the headers in the reads were stored
  using the old notation: every read has an id+".1" instead of the actual "/1".
  The program could not solve this problem because forward and reverse pairs had
  different number of sequences.
- Solution: As forward files had always more sequences than reverse files, the
  reverse files were filled with NNNNNNNNNNNNNNNN sequences until they reach
  the forward length.
- Yields: SRR\*.bam

## Submitting alignment jobs

Submit batch jobs for alignment

- Tool: nohup
- Usage: nohup <Your command here> &
- Problem: If using redirrection or pipes in nuhup command stderr is redirrected to stdout, corrupting the .bam file
- Solution: Explicitly state the redirrection of the .err file

```bash
nohup <Your command here> 2>*.err&
```

## Indexing of aligned samples

Required for HMMcopy commands and ichorCNA.

- Tool: [samtools index](http://www.htslib.org/doc/samtools-index.1.html)
- Usage:

```bash
samtools index SRR\*.bam
```

- Yields: SRR\*.bam.bai

## Count of reads

Required for ichorCNA.

- Tool: readCounter ([HMMcopy utils](https://github.com/shahcompbio/hmmcopy_utils))
- Problems encountered: Segmentation Fault (Core Dump) for sample SRR2130011.bam
- Solution: filter by chromosome: chr1-22 with specifying that
  on gcCounter readCounter (option -c) and in ichorCNA (--chrs).
- Usage:

```bash
/path/to/HMMcopy/bin/readCounter --window 1000 -c "chr1,chr2,chr3,chr4,chr5,chr6,chr7,chr8,chr9,chr10,chr11,chr12,chr13,chr14,chr15,chr16,chr17,chr18,chr19,chr20,chr21,chr22" -q 20 SRR\*.bam > SRR\*.wig
```

- Parameters: -w 1000000 -q 20
- Yields: SRR\*.wig

## GC count of non-overlapping windows

Required for ichorCNA.

- Tool: gcCounter([HMMcopy utils](https://github.com/shahcompbio/hmmcopy_utils))
- Data: from hg38 stored on the Computerome server.
- Parameters: -w 1000000
- Usage:

```bash
gcCounter Homo_sapiens_assembly38.fasta -w 1000000 --chromosome "chr1,chr2,chr3,chr4,chr5,chr6,chr7,chr8,chr9,chr10,chr11,chr12,chr13,chr14,chr15,chr16,chr17,chr18,chr19,chr20,chr21,chr22" > /home/ngscourse/projects/group8/hg38.1-22.mill.wig
```

## Panel of Normals

ichorCNA provides Panel of Normals from the human genome. However, as we have our
own healthy samples, generated with the same methodology, we should generate our own
Panel of Normals.

## Percentage of tumor in cfDNA sample

- Tool: [ichorCNA](https://github.com/broadinstitute/ichorCNA/wiki/Usage)
- Problem: Error in LoessPass. This error is caused because the LOESS regression
  can't solve a too sparse distribution of the reads.
- Solution: Use a longer window 1000000 in HMMcopy commands. First try was with 1000.
- Usage:

```bash
Rscript ../ichorCNA/scripts/runIchorCNA.R --id SRR2130022 --WIG SRR2130022.chr1-9.mill.wig --gcWig hg38.1-9.mill.wig --normalPanel ../ichorCNA/inst/extdata/HD_ULP_PoN_1Mb_median_normAutosome_mapScoreFiltered_median.rds --chrs "c(1:9)"
```

## Computing WPS

- Tool: [cfDNA](https://github.com/shendurelab/cfDNA)
- Problem: The tool was downloaded from github with some dependancies, such as using an old version of samtools. This version has the options of filtering by insert length, which is not possible with newer versions. This caused some confusion in use.
- Solution: Use the samtools binary provided in the github, not a locally installed version
- Problem: A filtering step in the process (./FilterUniqueBAM.py -p) was not functioning as it returned an corrpted file that downstream steps did not recognise as SAM/BAM format
- Solution: Remove this step and hope it does not bias the results to much

- Usage:

```bash
./samtools view -u -m 120 -M 180 ../bamFiles/SRR2130050.bam chr9:104292200-1042923400 | ./extractReadStartsFromBAM2Wig.py -p -r chr9:104292000-1042923600 -w 120 -c COVERAGE.wig.gz -n WPS.wig.gz -s STARTS.wig.gz
```

- Yields: SRR\*.coverage/wps.wig

## Computing WPS peak distances

- Tool: [cfDNA](https://github.com/shendurelab/cfDNA)
- Problem: Same as above, there was a problem with filtering, but the step was removed.
- Solution: Remove filtering step

- Usage:

```bash
./samtools view -u -m 120 -M 180 ../bamFiles/SRR2130050.bam chr9:104292200-1042923400 | ./extractReadStartsFromBAM2Wig.py -p -r chr9:104292200-1042923400 -w 120 -c OFF -s OFF | ./callPeaks.py -s > calls.bed
```

- Yields: SRR\*.bed
