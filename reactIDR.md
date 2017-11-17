# reactIDR computation

## Training
```
python src/IDR_hmm.py --train  --time 10 --core 6 --grid --param sample_parameters.txt --ref ref.fa --output sample.csv \
--case sample_case.ctss_bed.tab --cont sample_case.ctss_bed.tab
```
Trained parameters are written to sample_parameters.txt.
Posterior probability is written to `train_sample.csv.`

## Test
```
python src/IDR_hmm.py --test   --time 10 --core 6        --param sample_parameters.txt --ref ref.fa --output sample.csv \
--case sample_case.ctss_bed.tab --cont sample_case.ctss_bed.tab
```
Posterior probability is written to `test_sample.csv`.

## IDR computation
```
python src/IDR_hmm.py --global  --time 10 --core 6 --grid --param default_parameters.txt --ref ref.fa --output sample.csv \
--case sample_case.ctss_bed.tab --cont sample_case.ctss_bed.tab
```
Posterior probability is written to `global_sample.csv`.
Without `--idr` option, 1-irreproducible discovery rate is written.


## Option list

* time
* core
* ref
* DMS
* output
* independent
* threshold
