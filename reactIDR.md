# reactIDR computation

```
python src/IDR_hmm.py --train  --time 10 --core 6 --grid --param default_parameters.txt --ref ref.fa --output sample.csv \
--case sample_case.ctss_bed.tab --cont sample_case.ctss_bed.tab
python src/IDR_hmm.py --test   --time 10 --core 6        --param default_parameters.txt --ref ref.fa --output sample.csv \
--case sample_case.ctss_bed.tab --cont sample_case.ctss_bed.tab
python src/IDR_hmm.py --global  --time 10 --core 6 --grid --param default_parameters.txt --ref ref.fa --output sample.csv \
--case sample_case.ctss_bed.tab --cont sample_case.ctss_bed.tab
```
