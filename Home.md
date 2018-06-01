<br>

<img src="https://raw.githubusercontent.com/carushi/reactIDR/master/image/logo.png" width="250" height="40">

## Welcome to reactIDR wiki!

### How to start
```
git clone https://github.com/carushi/reactIDR
cd reactIDR/
python setup.py  build_ext -b reactIDR/
cd ../example && bash training.sh    # Run test
```

### Requirement
* python3
* numpy
* scikit-learn
* optional
  * seaborn (for visualization)
  * pandas (for visualization)
  * pymc (for pvalue-based score modeling)

### What is your input
* <b>Bam file</b>
    * Use [docker image](https://hub.docker.com/r/carushi/rt_end_counter/) to convert it to the bed file
    * [Move to tutorial](https://github.com/carushi/reactIDR/wiki/Docker)
    * Our shell script is also available [here](https://github.com/carushi/RT_end_counter)
* <b>Bed file</b>
    * Use our scripts to convert it to the tab file
    * [Move to tutorial](https://github.com/carushi/reactIDR/wiki/Preprocessing)
* <b>Tab file (as shown below) </b>
    * Run reactIDR!
    * PARS format shown as below
    * separated by `<tab>` and `;`
    * [Move to tutorial](https://github.com/carushi/reactIDR/wiki/reactIDR)

```
key       <tab> score1          <tab> score2        <tab> (score3)
gene name <tab> 1;2;3;0;4;1;... <tab> 2;5;10;11;... <tab> ()
```

