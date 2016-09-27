So I did not find a easy way to parse PatentIn formatted sequence listings back into FASTA.

BUT

In Sublime, deleted everything that was not what I needed, leaving a
line like `>heavy chain mab1` followed by mulitple lines of sequence
formatted like this:   

    Glu Val Gln Leu Gln Gln Ser Gly Pro Glu Leu Val Lys 
    Pro Gly AlaSer Val Arg Ile Ser Cys Lys Ala Ser Gly 
    Tyr Thr Phe Thr Asp Ser Tyr Met Asn Trp Val Lys Gln 
    Ser His Gly   

Then used option-left-click in Sublime to create a vertical multiline cursor, then backspaced once
resulting in all of the mulitple lines for a sequence collapsing to a single line.   

Did that for each sequence (its pretty quick). Result is essentially a multiple sequence fasta file
except the the sequence is in 3-letter format.   

Then opened up a python interpreter and ran this snippet   

    from Bio.SeqUtils import seq1
    from Bio.SeqIO.FastaIO import SimpleFastaParser
    
    with open ("PAT054025_WO_PCT_Sequence_ListingIRM.txt") as fh:
    	for values in SimpleFastaParser(fh):
    		print ">",values[0],"\n",seq1(values[1])

et voila, looks like this:   

    > light chain V region of MAB1 
    DVVLTQTPLTLSVTIGQPASISCKSSQSLFDSDGKTYLNWLLQRPGQSPKRLVYLVSKLDSGVPDRFTGSGSGTYFTLKISRVEAEDLGIYYCWQGTHFPFTFGSGTKLEIK
    > heavy chain V region of MAB2 
    EVQLQQSGPELVKPGTSVKISCKASGYTFTDSYMNWMKESHGKSLEWIGDINPNNGGTSYNRKFKGKATLTVDKSSSTAYMELRSLTSEDSAVYYCARENWEGDNWGQGTTLTVSS

Put these in a new file segregated by light and heavy chains, then made blast databases out of them:   

    makeblastdb -in light_chains.fa -dbtype prot

Then blasted a fasta file of XOMA sequences against it   

    blastp –db light_chains.fa –query xoma_lc.fa –out results.ou`   

Finally compiled the identities from the output into an excel table for Diane