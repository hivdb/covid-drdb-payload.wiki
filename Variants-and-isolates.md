DRDB database stores information tables of [variants](../tree/master/tables/variants.csv), [isolates](../tree/master/tables/isolates.csv), and [isolate mutations](../tree/master/tables/isolate_mutations.csv). This wiki page provides the general guidance and rules of how to maintain these tables.

## Definition

A **variant** is a set of sequences, in which the Spike amino acid mutations matched a predefined list of amino acid mutations. For example, Variant "Alpha" is any sequences (roughly) contains the Spike mutations Δ69-70 + Δ144-145 + N501Y + A570D + D614G + P681H + T716I + S982A + D1118H.

An **isolate** is a set of sequences which are identical at amino acid level. Isolate is the subclass unit of variant. The `variants` table and the `isolates` table have a one-to-many relationship.

An **isolate** mutation is a combination of isolate name, gene, position and amino acid which is differed from Wuhan-Hu-1 reference sequence. The `isolates` table and the `isolate_mutations` table have a one-to-many relationship.


## Mutation format

An amino acid mutation always contains following four aspects:

1. Gene (`gene`)
2. Position in the gene (`position`)
3. Reference amino acid (`refAA`)
4. Mutant amino acid / indel / stop (`mutAA`)

Two type of formats are used when a mutation need to be represent as text:

### Non-display format

This format is used mainly by `isolates.isolate_name`. It is the "internal" format of the database and is more friendly to machine.

1. A mutation should start with the `gene`, followed by a colon, the `position` and end with the `mutAA`. E.g. nsp2:106L, RdRP:323L, ORF3a:257del.
2. For insertion mutations, "ins" should be used at the place of `refAA`.
3. For deletion mutations, "del" should be used at the place of `refAA`.
4. For stop codons, "stop" should be used at the place of `refAA`.

To represent a list of mutations, the mutations must be sorted by their location in the genome first. Plus symbol "+" should be used to join the list. The `gene` should be omitted if the mutation is not the first of the gene. For example, `RdRP:323L+S:69del+70del+144del+145del+501Y+570D+614G+681H+716I+982A+1118H`.

### Display format

This format is used when the text will be showed on website/program. It is more friendly to human reader.

1. A mutation should start with the `gene`, followed by a colon, the `refAA`, `position` and end with the `mutAA`. E.g. nsp2:P106L, RdRP:P323L. ORF3a:N257del, with following two exception:
   a. For mutations of Spike gene, the `gene` should be omitted: A222V, S501Y, D614G, etc.
   b. For deletions, the `refAA` should be omitted and `mutAA` should be placed before the position: Δ144, ORF3a:Δ257.
2. Neighboring deletions should be represented as one, and use dash to connect the position begin and end: nsp6:Δ107-109, Δ69-70.
3. For insertion mutations, "ins" should be used at the place of `refAA`.
4. For stop codons, "*" should be used at the place of `refAA`.

To represent a list of mutations,  the mutations must be sorted by their location in the genome first. Plus symbol with two space " + " should be used to join the list. The `gene` should be omitted if the mutation is not the first of the gene. For example, `RdRP:P323L + Δ69-70 + Δ144-145 + N501Y + A570D + D614G + P681H + T716I + S982A + D1118H`.

## Variants

### Naming rules

In general, the widest used name should be used as the primary name of a variant/lineage. In addition, modifier can be added after the variant main name.

1. If a variant is an WHO VOC or VOI, the WHO name (Alpha, Beta, etc) should be used. The PANGOLIN lineage name should be listed as the first synonym in [variant_synonyms.csv](../tree/master/tables/variant_synonyms.csv).
2. If a variant is not an WHO VOC and VOI, the PANGOLIN lineage name should be used.
3. Modifier can be added to variant in following formats:
   a. To indicate an additional mutation, use a slash followed by the mutation with its reference. E.g. Alpha/E484K.
   b. To indicate a missing mutation, use "w/o" followed by the mutation with its reference. E.g. Iota w/o E484K.

### Variant modifiers: the rationale and when to use

The variant is a key aggregation factor that used by our data summary program and has the potential to be used by others too. The modifiers can better distinguish neutralization results with important mutations from those without.

Therefor, only important mutations should be added as modifiers. Here is an incomplete list of rules of calling important mutations:

1. The mutation must be a known resistance mutation;
2. The mutation must located in the important region (e.g. RBD/RBM); or
3. The mutation must be the major topic of a study that is relative to the variant.

### Synonyms

A variant can have multiple [synonyms](../tree/master/tables/variant_synonyms.csv). In our program, the synonyms are displayed with variant primary name when space is allowed. Following can be added as a synonym:

1. If a variant includes only one or two Spike mutations, the display format can be added as a synonym. For example, "D614G" can be added as the synonym of "B.1".
2. If a variant uses WHO name, the PANGOLIN name should be added as a synonym. For example, "Alpha" as the primary name and "B.1.1.7" as the synonym.
3. Name suggested by author can be also added as a synonym. For example, "A.27/A227V" as the primary name and "A.27.RN" as the synonym.