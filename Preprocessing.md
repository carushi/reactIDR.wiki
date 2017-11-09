* Preprocessing
	* You already have ctss.bed and cov.bed from a bam file using docker image.
```
python script/bed_to_pars_format.py --offset -1 --fasta fast.fa ctss.bed
# convert read count bed to tab and count the number of each base at modified sites
python script/bed_to_pars_format.py --offset 0 --fasta fast.fa cov.bed
# convert coverage bed to computation
python src/score_converter.py --merge --output control_ctss sample1.ctss.bed.tab sample2.ctss.bed.tab
# merge replicate data
python src/score_converter.py --score icshape --skip_header --integrated --ouput sample case_ctss.bed.tab control_ctss.bed.tab
# compute icshape score
```

