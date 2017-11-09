* IDR computation
```
python src/IDR_hmm.py --train --time 10 --core 6 --grid --param sample_param.txt --ref ref.fa --output sample.csv
python src/IDR_hmm.py --test  --time 10 --core 6        --param sample_param.txt --ref ref.fa --output sample.csv
```
