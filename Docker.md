# Convert bam files to bed files


## Workflow
1. [Install Docker](#head1)
1. [Pull and run docker image](#head2)
1. [Copy bam files from your local shell (or mount your local directory)](#head3)
1. [Run scripts](#head4)
1. [Copy the results to your local shell](#head5)




## Requirement

* Docker

If you don't want to use the docker image and samtools and bedtools are available locally,
you can use script files available at [https://github.com/carushi/RT_end_counter](https://github.com/carushi/RT_end_counter).
<br>

***

## <a name="head1"></a>1. Install Docker
[Check here.](https://docs.docker.com/engine/installation/#supported-platforms)

## <a name="head2"></a>2. Pull and run docker image
```
docker pull carushi/rt_end_counter
docker run -it carushi/rt_end_counter /bin/bash
```
At that time, check your container_id ((e.g., aabbcc112233).

## <a name="head3"></a>3. Copy bam files from your local shell 

```
docker cp host/directory/test.bam container_id:/docker/directory/
```
Or mount your local directory.

## <a name="head4"></a>4. Run scripts

```
bash count_and_cov.sh /docker/directory/test.bam (test2.bam test3.bam...)
```

### Options:

* -q <qual>(the minimum quality to be remained)
  * Default: 0
  * Reads whose quality is less than qual are filtered.
* -l <lcut>(the minimum length to be remained)
  * Default: 300
  * Reads whose length is less than lcut are filtered.
  * <b>Remove sequencing reads of the maximum length</b> because reads without any truncation cannot detect the probing sites.
* -k
  * Keep temporary files for any purpose.

## <a name="head5"></a>5. Copy the results to your local shell

```
docker cp container_id:/docker/directory/filename.bed host/directory/
```


