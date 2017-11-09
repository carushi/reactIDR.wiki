<br>

<img src="https://raw.githubusercontent.com/carushi/reactIDR/master/image/logo.png" width="250" height="40">

## Welcome to reactIDR wiki!

### How to start
```
git clone https://github.com/carushi/ParasoR
cd ParasoR/src
git checkout tags/v1.0.0
python setup.py  build_ext --inplace # cython build
cd ../example && bash training.sh    # Run test
```

### Requirement
* python3
* numpy
* scikit-learn

### What is your input
* Bam file
    * Use ![docker image](https://hub.docker.com/r/carushi/rt_end_counter/) to convert to the bed file
    * ![How to](https://github.com/carushi/ParasoR/wiki/_Docker)
* Bed file
    * Use scripts to convert to the tab file
    * ![How to](https://github.com/carushi/ParasoR/wiki/_Preprocessing)
* Tab file
    * Run reactIDR!
    * PARS format shown as below
    * separated by tab and `;`
```
key       <tab> score1          <tab> score2        <tab> (score3)
gene name <tab> 1;2;3;0;4;1;... <tab> 2;5;10;11;... <tab> ()
```

* IDR computation
```
python src/IDR_hmm.py --train --time 10 --core 6 --grid --param sample_param.txt --ref ref.fa --output sample.csv
python src/IDR_hmm.py --test  --time 10 --core 6        --param sample_param.txt --ref ref.fa --output sample.csv
```
