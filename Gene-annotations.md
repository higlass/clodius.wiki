#### Whole data

```
python scripts/tileBedFileByImportance.py \
    --max-per-tile 60 --importance-column 5 \
    ~/data/genbank-data/human/geneAnnotationsExonUnions.bed \
    ~/projects/higlass-server/data/gene-annotations-hg19.db

aws s3 cp ~/projects/higlass-server/data/gene-annotations-hg19.db \
    s3://pkerp/public/hg-server/data/
```


#### Sample data

```
head -n 100 ~/data/genbank-data/human/geneAnnotationsExonUnions.bed \
    > test/sample_data/geneAnnotationsExonsUnions.short.bed

python scripts/tileBedFileByImportance.py test/sample_data/geneAnnotationsExonsUnions.short.bed \
    --max-per-tile 60 --importance-column 5 \
    test/sample_data/gene_annotations.short.db
cp test/sample_data/gene_annotations.short.db ~/projects/higlass-server/data/

aws s3 cp ~/projects/higlass-server/data/gene_annotations.short.db s3://pkerp/public/
```

#### Aggregation:

```
python scripts/conversion_wrapper.py --input_file <full_path_to_input_file> \
 --data_type gene_annotation
# creates <full_path_to_input_file>.multires.bed
```

### Starting from Genbank

```
wget -P ~/data/genbank-data/human/ http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/refGene.txt.gz

# remove entries to chr6_...
gzcat ~/data/genbank-data/human/refGene.txt.gz | awk -F $'\t' '{if (!($3 ~ /_/)) print;}' | sort -k2 > ~/data/genbank-data/human/sorted_refGene



grep ^9606 ~/data/genbank-data/gene2refseq | grep "Reference GRCh38" | grep "NC_" > ~/data/genbank-data/human/gene2refseq
cat ~/data/genbank-data/gene_info | grep ^9606  > ~/data/genbank-data/human/gene_info
grep ^9606 ~/data/genbank-data/gene2pubmed > ~/data/genbank-data/human/gene2pubmed

# output -> geneid \t citation_count
cat ~/data/genbank-data/human/gene2pubmed | awk '{print $2}' | uniq -c | awk '{print $2 "\t" $1}' > ~/data/genbank-data/human/gene2pubmed-count

# output -> geneid \t refseq_id
cat ~/data/genbank-data/human/gene2refseq | awk -F $'\t' '{ split($4,a,"."); if (a[1] != "-") print $2 "\t" a[1];}' | uniq  > ~/data/genbank-data/human/geneid_refseqid

#output -> geneid \t refseq_id \t citation_count
join ~/data/genbank-data/human/geneid_refseqid ~/data/genbank-data/human/gene2pubmed-count  | sort -k2 > ~/data/genbank-data/human/geneid_refseqid_count


# output -> geneid \t refseq_id \t chr (5) \t strand(6) \t txStart(7) \t txEnd(8) \t cdsStart(9) \t cdsEnd (10) \t exonCount(11) \t exonStarts(12) \t exonEnds(13)

join -1 2 -2 2 ~/data/genbank-data/human/geneid_refseqid_count ~/data/genbank-data/human/sorted_refGene | awk '{ print $2 "\t" $1 "\t" $5 "\t" $6 "\t" $7 "\t" $8 "\t" $9 "\t" $10 "\t" $11 "\t" $12 "\t" $13 "\t" $3; }' | sort -k1   > ~/data/genbank-data/human/geneid_refGene_count


# output -> geneid \t symbol \t gene_type \t name \t citation_count

join -1 2 -2 1 -t $'\t' ~/data/genbank-data/human/gene_info ~/data/genbank-data/human/gene2pubmed-count | awk -F $'\t' '{print $1 "\t" $3 "\t" $10 "\t" $12 "\t" $16}' | sort -k1 > ~/data/genbank-data/human/gene_subinfo_citation_count


# 1: chr (chr1)
# 2: txStart (52301201) [9]
# 3: txEnd (52317145) [10]
# 4: geneName (ACVRL1)   [2]
# 5: citationCount (123) [16]
# 6: strand (+)  [8]
# 7: refseqId (NM_000020)
# 8: geneId (94) [1]
# 9: geneType (protein-coding)
# 10: geneDesc (activin A receptor type II-like 1)
# 11: cdsStart (52306258)
# 12: cdsEnd (52314677)
# 14: exonStarts (52301201,52306253,52306882,52307342,52307757,52308222,52309008,52309819,52312768,52314542,)
# 15: exonEnds (52301479,52306319,52307134,52307554,52307857,52308369,52309284,52310017,52312899,52317145,)

join -t $'\t' ~/data/genbank-data/human/gene_subinfo_citation_count ~/data/genbank-data/human/geneid_refGene_count | awk -F $'\t' '{print $7 "\t" $9 "\t" $10 "\t" $2 "\t" $16 "\t" $8 "\t" $6 "\t" $1 "\t" $3 "\t" $4 "\t" $11 "\t" $12 "\t" $14 "\t" $15}' > ~/data/genbank-data/human/geneAnnotations.bed

python scripts/exonU.py ~/data/genbank-data/human/geneAnnotations.bed > ~/data/genbank-data/human/geneAnnotationsExonUnions.bed

# pip install negspy
# convert chromosome positions to genome positions
# cat ~/data/genbank-data/human/geneid_refGene_count | chr_pos_to_genome_pos.py -c 3:5,3:6,3:7,3:8,3:10,3:11 > ~/data/genbank-data/human/genome_geneid_refGene_count
```
