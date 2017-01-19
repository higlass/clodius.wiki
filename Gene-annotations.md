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