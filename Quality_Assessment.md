## Basic Usage

The Quality_Assessment handler runs [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) on a list of FASTQ samples.
FastQC can process any type of FASTQ encoding and can handle sample inputs that are gzipped or bzipped.
Running Quality_Assessment will produce a HTML document for each sample and a summary file for all samples containing metrics on the sequence quality, sequence length distribution, sequence duplication levels, adapter content, and other quality statistics.
For more information on these metrics, view the [FastQC documentation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

To run Quality_Assessment, all common and handler-specific variables must be defined within the [configuration file](https://github.com/LappalainenLab/RNApipeline/wiki/Configuration).
Once the variables have been defined, Quality_Assessment can be submitted to a job scheduler with the following command (assuming that you are in the directory containing RNApipeline):

```shell
./main.sh Quality_Assessment proj.conf
```

## Handler-Specific Variables

The following are a list of variables that need to be defined within [the configuration file](https://github.com/LappalainenLab/RNApipeline/wiki/Configuration).
In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `QA_QSUB` | QSub settings for batch submission |

## Output

Quality_Assessment will output a HTML and a zip file for each sample in your raw sample list using [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/).
To view the HTML files, open them using your favorite web browser.

## Dependencies

The Quality_Assessment handler depends on:

 - [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
 - [GNU Parallel](http://www.gnu.org/software/parallel/)
 - [The Grid Engine](http://www.univa.com/)

#### Next: [Sequence_Trimming](https://github.com/LappalainenLab/RNApipeline/wiki/Sequence_Trimming)
