# Guide to Scripts | Οδηγός για προγράμματα επεξεργασίας

This guide covers the contents of the `scripts/` directory.

Αυτός ο οδηγός καλύπτει τα περιεχόμενα του φακέλου `scripts/` μόνο.

<table>
<thead>
<tr><th>File</th><th>Exlanation</th></tr></thead>
<thead><tr><th colspan="2">(Folder) conversion/ </th></tr></thead>
<tr><td> multiple_xml_files.py </td><td>  Use to deal with multiple xml files nested in directory, format common with OPUS</td></tr>
<tr><td> pickle_to_sql.py </td><td>  Pickle file to SQLITE (words) - use for tokenizer</td></tr>
<tr><td> pickle_to_sql_sentences.py </td><td>  Pickle file to SQLITE (sentences) - use for RoBERTa, etc</td></tr>

<thead><tr><th colspan="2">(Folder) lda/ </th></tr></thead>
<tr><td> lda_post.py </td><td>  Run this to prepare LDA</td></tr>
<tr><td> lda_pre.py </td><td>  Run this to visualize LDA *consider Jupyter notebooks</td></tr>

<thead><tr><th colspan="2">(Folder) training/ </th></tr></thead>
<tr><td> Dockerfile </td><td>  For docker build as container</td></tr>
<tr><td> requirements.txt </td><td>  Python requirements for training</td></tr>
<tr><td> script.py </td><td>  Command line script; use python script.py --help for parameters</td></tr>

<thead><tr><th colspan="2">(Folder) tokenizer/ </th></tr></thead>
<tr><td> train_bpe.py </td><td>  Train tokenizer with Byte Pair Encoding</td></tr>
<tr><td> train_bpe_thread.py </td><td>  Train tokenizer with Byte Pair Encoding</td></tr>
</table>
