Guide to wiki contents:
 * [Installing dependencies](https://github.com/sestaton/HMMER2GO/wiki/Installing-dependencies)
<br></br>

Basic usage information for HMMER2GO can be obtained by executing the program with no arguments.

    $ hmmer2go
    Available commands:
    
      commands: list the application's commands
          help: display a command's help screen

         fetch: Download the latest Pfam2GO mappings.
        getorf: Run EMBOSS getorf and extract longest reading frames.
      mapterms: Map PFAM IDs from HMMscan search to GO terms.
        search: Run HMMscan on translated ORFs against Pfam database.

Usage information for each command can be obtained with "help" command followed by the name of the command. For example,

    $ hmmer2go help getorf
    hmmer2go getorf [-ilostv] [long options...]
    
    	-i --infile      The fasta files to be translated
    	-o --outfile     A file to place the translated sequences
    	-l --orflen      The minimum length for which to report an ORF
    	-t --translate   Determines what to report for each ORF
    	-s --sameframe   Report all ORFs in the same (sense) frame
    	--nm --nomet     Do not report only those ORFs starting with
    	                 Methionine
    	-v --verbose     Print results to the terminal


