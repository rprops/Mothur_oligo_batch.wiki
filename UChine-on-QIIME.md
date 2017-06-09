```
# Create group file
grep ">" seqs.fna | sed "s/>//g" | awk -F "\t" '{print $2 "\t" $1}' >> groups.tsv
# Remove underscores and everything after it (_numberofsequence in QIIME)
sed 's/_.*//' groups.tsv > groups_formatted.tsv
# Mothur convert : to _ to do this for the group file too
sed -i 's/:/_/g' groups_formatted.tsv
# Count unique samples (to make sure)
cut -f 2 groups_formatted.tsv | sort | uniq | wc -l
# Remove sample names from seqs file (they can be mapped to samples with the group file)
# The below code will remove everything before the "SN" pattern which was the start of the sequence name in 
# the test file
sed 's/>.*SN/>SN/g' seqs.fna > seqs_formatted.fna
# In mothur
## Get name file
unique.seqs(fasta=seqs_formatted.fna)
## Get count file
count.seqs(name=seqs_formatted.names, group=groups_formatted.tsv)
## run uchime
chimera.uchime(fasta=seqs_formatted.unique.fna, count=seqs_formatted.count_table, dereplicate=t)
```