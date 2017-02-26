Welcome to the snorna_cd_box.py wiki!
<h2>snorna_cd_box.py</h2>
<p>
<b>snorna_cd_box.py</b> is a python program that reads a fasta file, containing Small Nucleolar RNA (SNORNA)
sequences, and search CDbox motives. It produces an annotated version with all the possibilities that fits
the <b>structures</b> restrictions (see below).

<h3>File list/Documentation</h3>
<ul>
        <li><b>snorna_cd_box.py</b></li>
                <p>
                Python program source code. The subject of this repository. Compatible with python 2 or 3,
                you only has to change last word of first line: 'python' or 'python3'.<h2>snorna_cd_box.py</h2>
<p>
<b>snorna_cd_box.py</b> is a python program that reads a fasta file, containing Small Nucleolar RNA (SNORNA)
sequences, and search CDbox motives. It produces an annotated version with all the possibilities that fits
the <b>structures</b> restrictions (see below).

<h3>File list/Documentation</h3>
<ul>
        <li><b>snorna_cd_box.py</b></li>
                <p>
                Python program source code. The subject of this repository. Compatible with python 2 or 3,
                you only has to change last word of first line: 'python' or 'python3'.
                <p>
                Can be configured through property arguments (prop=value) that can be supplied in command
                line or in properties file (see next point).

        <li><b>snorna_cd_box.properties</b></li>
                <p>
                Properties file for snorna_cd_box.py. Example contents:
<pre>
structures=<4-20>Dbox<10-100>Cbox<4-120>,<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
annot_type=plexy
cboxfile=cbox.dat
dboxfile=dbox.dat
infile=targetseq.fa
outfile=targetseqAnnotated.fa
</pre>
        <ul>
                <li><b>structures</b></li>
<pre>
<4-20>Dbox<10-100>Cbox<4-120>,<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
</pre>
                        <p>
                        is a combination of two structures definition, separated by comma:
<pre>
<4-20>Dbox<10-100>Cbox<4-120>
<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
</pre>
                        <p>
                        Each structure is composed for a concatenation of raw DNA sequences alternated with Cbox or Dbox motives 
                        <ul>
                                <li>raw DNA sequence is specified by a range of length (nucleotide amount)</li>
                                <ul>
                                        <li>open angle bracket: <b>&lt;</b> </li>
                                        <li>min length</li>
                                        <li>hyphen <b>-</b></li>
                                        <li>max length</li>
                                        <li>close angle bracket: <b>&gt;</b> </li>
                                </ul>
                                <p>
                                assembled this way: <b>&lt;</b>min_length<b>-</b>max_length<b>&gt;</b>
                                <li>Cbox or Dbox motives are specified by <b>Cbox</b> or <b>Dbox</b> text.</li>
                        </ul>
                        <p>
                <li><b>annot_type</b></li>
                        <p>
                        <b>plexy</b> is the only possibility supported yet. It is intended to work with
                        <a href="http://www.bioinf.uni-leipzig.de/Software/PLEXY/"><b>PLEXY</b></a> tool.
                <li><b>cboxfile</b></li>
                        <p>
                        Cbox motives file (see below).
                <li><b>dboxfile</b></li>
                        <p>
                        Dbox motives file (see below).
                <li><b>infile</b></li>
                        <p>
                        Input file (see below).
                <li><b>outfile</b></li>
                        <p>
                        Output file (see below).
        </ul>
        <p>
        <li><b>cms_bi.py</b></li>
        <p>
        Python source code. It contains modules related with common functions in bioinformatics. Hence <b>_bi</b>.

        <li><b>cms_util.py</b></li>
        <p>
        Python source code. It contains modules related with common functions in general programming.

        <li><b>cbox.dat</b></li>
                <p>
                Data for Cbox motives. Example contents:
<pre>
NTGATGN
</pre>
        <p>
        As you can see, this program supports multivalue ambiguous characters by internally expanding its possibilities.

        <li><b>dbox.dat</b></li>
                <p>
                Data for Dbox motives. Example contents:
<pre>
ATGA
CAGA
CTGA
</pre>
                <p>
        <li><b>targetseq.fa</b></li>
        <p>
        Input example to test and understand program's functionality.

        <li><b>targetseqAnnotated.fa</b></li>
        <p>
        Output example. This is an optional argument. Its contents is the result of program run with supplied data (see next point)

<h3>Test run</h3>
<p>
Upon executing this command:
<pre>
./snorna_cd_box.py properties=snorna_cd_box.properties
</pre>
<p>
...this input data:
<pre>
&gt;sequence1
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
</pre>
<p>
...produces this output:
<pre>
&gt;sequence1_ATGA_9_ATGATGG_28
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_ATGA_9_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_ATGA_28_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_CAGA_59_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_ATGA_9_ATGATGG_28_CAGA_59_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
</pre>
<h3>Explanation</h3>
<p>
In every description line (those beginning with '&gt;') the program adds annotations of position of Cbox or Dbox,
according with <b>Plexy</b> protocol (see above).
<p>
In this case one input sequence produces 5 output sequences (all of them equal) with different annotations in each
description line. This is because the program generates <b>all</b> the possibilities. According with second structure,
there is only a possibility, the last one:
<pre>
<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
</pre>
<p>
...but according with first structure there are four possibilities because there are more than one Cbox and more than one
Dbox and intercalated sequences restrictions allows for different combinations. Note that in position 28 there is a sequence
that can be considered as Cbox or Dbox motive.
<pre>
<4-20>Dbox<10-100>Cbox<4-120>
</pre>
</ul>
                <p>
                Can be configured through property arguments (prop=value) that can be supplied in command
                line or in properties file (see next point).

        <li><b>snorna_cd_box.properties</b></li><h2>snorna_cd_box.py</h2>
<p>
<b>snorna_cd_box.py</b> is a python program that reads a fasta file, containing Small Nucleolar RNA (SNORNA)
sequences, and search CDbox motives. It produces an annotated version with all the possibilities that fits
the <b>structures</b> restrictions (see below).

<h3>File list/Documentation</h3>
<ul>
        <li><b>snorna_cd_box.py</b></li>
                <p>
                Python program source code. The subject of this repository. Compatible with python 2 or 3,
                you only has to change last word of first line: 'python' or 'python3'.
                <p>
                Can be configured through property arguments (prop=value) that can be supplied in command
                line or in properties file (see next point).

        <li><b>snorna_cd_box.properties</b></li>
                <p>
                Properties file for snorna_cd_box.py. Example contents:
<pre>
structures=<4-20>Dbox<10-100>Cbox<4-120>,<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
annot_type=plexy
cboxfile=cbox.dat
dboxfile=dbox.dat
infile=targetseq.fa
outfile=targetseqAnnotated.fa
</pre>
        <ul>
                <li><b>structures</b></li>
<pre>
<4-20>Dbox<10-100>Cbox<4-120>,<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
</pre>
                        <p>
                        is a combination of two structures definition, separated by comma:
<pre>
<4-20>Dbox<10-100>Cbox<4-120>
<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
</pre>
                        <p>
                        Each structure is composed for a concatenation of raw DNA sequences alternated with Cbox or Dbox motives 
                        <ul>
                                <li>raw DNA sequence is specified by a range of length (nucleotide amount)</li>
                                <ul>
                                        <li>open angle bracket: <b>&lt;</b> </li>
                                        <li>min length</li>
                                        <li>hyphen <b>-</b></li>
                                        <li>max length</li>
                                        <li>close angle bracket: <b>&gt;</b> </li>
                                </ul>
                                <p>
                                assembled this way: <b>&lt;</b>min_length<b>-</b>max_length<b>&gt;</b>
                                <li>Cbox or Dbox motives are specified by <b>Cbox</b> or <b>Dbox</b> text.</li>
                        </ul>
                        <p>
                <li><b>annot_type</b></li>
                        <p>
                        <b>plexy</b> is the only possibility supported yet. It is intended to work with
                        <a href="http://www.bioinf.uni-leipzig.de/Software/PLEXY/"><b>PLEXY</b></a> tool.
                <li><b>cboxfile</b></li>
                        <p>
                        Cbox motives file (see below).
                <li><b>dboxfile</b></li>
                        <p>
                        Dbox motives file (see below).
                <li><b>infile</b></li>
                        <p>
                        Input file (see below).
                <li><b>outfile</b></li>
                        <p>
                        Output file (see below).
        </ul>
        <p>
        <li><b>cms_bi.py</b></li>
        <p>
        Python source code. It contains modules related with common functions in bioinformatics. Hence <b>_bi</b>.

        <li><b>cms_util.py</b></li>
        <p>
        Python source code. It contains modules related with common functions in general programming.

        <li><b>cbox.dat</b></li>
                <p>
                Data for Cbox motives. Example contents:
<pre>
NTGATGN
</pre>
        <p>
        As you can see, this program supports multivalue ambiguous characters by internally expanding its possibilities.

        <li><b>dbox.dat</b></li>
                <p>
                Data for Dbox motives. Example contents:
<pre>
ATGA
CAGA
CTGA
</pre>
                <p>
        <li><b>targetseq.fa</b></li>
        <p>
        Input example to test and understand program's functionality.

        <li><b>targetseqAnnotated.fa</b></li>
        <p>
        Output example. This is an optional argument. Its contents is the result of program run with supplied data (see next point)

<h3>Test run</h3>
<p>
Upon executing this command:
<pre>
./snorna_cd_box.py properties=snorna_cd_box.properties
</pre>
<p>
...this input data:
<pre>
&gt;sequence1
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
</pre>
<p>
...produces this output:
<pre>
&gt;sequence1_ATGA_9_ATGATGG_28
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_ATGA_9_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_ATGA_28_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_CAGA_59_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_ATGA_9_ATGATGG_28_CAGA_59_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
</pre>
<h3>Explanation</h3>
<p>
In every description line (those beginning with '&gt;') the program adds annotations of position of Cbox or Dbox,
according with <b>Plexy</b> protocol (see above).
<p>
In this case one input sequence produces 5 output sequences (all of them equal) with different annotations in each
description line. This is because the program generates <b>all</b> the possibilities. According with second structure,
there is only a possibility, the last one:
<pre>
<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
</pre>
<p>
...but according with first structure there are four possibilities because there are more than one Cbox and more than one
Dbox and intercalated sequences restrictions allows for different combinations. Note that in position 28 there is a sequence
that can be considered as Cbox or Dbox motive.
<pre>
<4-20>Dbox<10-100>Cbox<4-120>
</pre>
</ul>
                <p>
                Properties file for snorna_cd_box.py. Example contents:
<pre>
structures=<4-20>Dbox<10-100>Cbox<4-120>,<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
annot_type=plexy
cboxfile=cbox.dat
dboxfile=dbox.dat
infile=targetseq.fa
outfile=targetseqAnnotated.fa
</pre>
        <ul>
                <li><b>structures</b></li>
<pre>
<4-20>Dbox<10-100>Cbox<4-120>,<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
</pre>
                        <p>
                        is a combination of two structures definition, separated by comma:
<pre>
<4-20>Dbox<10-100>Cbox<4-120>
<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
</pre>
                        <p>
                        Each structure is composed for a concatenation of raw DNA sequences alternated with Cbox or Dbox motives 
                        <ul>
                                <li>raw DNA sequence is specified by a range of length (nucleotide amount)</li>
                                <ul>
                                        <li>open angle bracket: <b>&lt;</b> </li>
                                        <li>min length</li>
                                        <li>hyphen <b>-</b></li>
                                        <li>max length</li>
                                        <li>close angle bracket: <b>&gt;</b> </li>
                                </ul>
                                <p>
                                assembled this way: <b>&lt;</b>min_length<b>-</b>max_length<b>&gt;</b>
                                <li>Cbox or Dbox motives are specified by <b>Cbox</b> or <b>Dbox</b> text.</li>
                        </ul>
                        <p>
                <li><b>annot_type</b></li>
                        <p>
                        <b>plexy</b> is the only possibility supported yet. It is intended to work with
                        <a href="http://www.bioinf.uni-leipzig.de/Software/PLEXY/"><b>PLEXY</b></a> tool.
                <li><b>cboxfile</b></li>
                        <p>
                        Cbox motives file (see below).
                <li><b>dboxfile</b></li>
                        <p>
                        Dbox motives file (see below).
                <li><b>infile</b></li>
                        <p>
                        Input file (see below).
                <li><b>outfile</b></li>
                        <p>
                        Output file (see below).
        </ul>
        <p>
        <li><b>cms_bi.py</b></li>
        <p>
        Python source code. It contains modules related with common functions in bioinformatics. Hence <b>_bi</b>.

        <li><b>cms_util.py</b></li>
        <p>
        Python source code. It contains modules related with common functions in general programming.

        <li><b>cbox.dat</b></li>
                <p>
                Data for Cbox motives. Example contents:
<pre>
NTGATGN
</pre>
        <p>
        As you can see, this program supports multivalue ambiguous characters by internally expanding its possibilities.

        <li><b>dbox.dat</b></li>
                <p>
                Data for Dbox motives. Example contents:
<pre>
ATGA
CAGA
CTGA
</pre>
                <p>
        <li><b>targetseq.fa</b></li>
        <p>
        Input example to test and understand program's functionality.

        <li><b>targetseqAnnotated.fa</b></li>
        <p>
        Output example. This is an optional argument. Its contents is the result of program run with supplied data (see next point)

<h3>Test run</h3>
<p>
Upon executing this command:
<pre>
./snorna_cd_box.py properties=snorna_cd_box.properties
</pre>
<p>
...this input data:
<pre>
&gt;sequence1
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
</pre>
<p>
...produces this output:
<pre>
&gt;sequence1_ATGA_9_ATGATGG_28
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_ATGA_9_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_ATGA_28_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_CAGA_59_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
&gt;sequence1_ATGA_9_ATGATGG_28_CAGA_59_GTGATGC_82
AAAAAAAAATGAAAAAAAAAAAAAAAAATGATGGAAAAAAAAAAAAAAAAAAAAAAAACAGAAAAAAAAAAAAAAAAAAAAGTGATGCAAAAAAAAAAAAAAAAAA
</pre>
<h3>Explanation</h3>
<p>
In every description line (those beginning with '&gt;') the program adds annotations of position of Cbox or Dbox,
according with <b>Plexy</b> protocol (see above).
<p>
In this case one input sequence produces 5 output sequences (all of them equal) with different annotations in each
description line. This is because the program generates <b>all</b> the possibilities. According with second structure,
there is only a possibility, the last one:
<pre>
<4-120>Dbox<11-101>Cbox<12-102>Dbox<13-103>Cbox<4-120>
</pre>
<p>
...but according with first structure
<pre>
<4-20>Dbox<10-100>Cbox<4-120>
</pre>
there are four possibilities because there are more than one Cbox and more than one Dbox and intercalated sequences
restrictions allows for different combinations. Note that in position 28 there is a sequence that can be considered as Cbox or Dbox motive.
</ul>