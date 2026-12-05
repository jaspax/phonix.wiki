# Examples

The following examples illustrate common use cases for Phonix.

## Romanian

The following files define a phonology for contemporary Romanian, and illustrate how most
of the surface alternations in modern Romanian can be derived. Note that the example is
somewhat incomplete: the input represents an internal reconstruction of Proto-Romanian,
not Proto-Romance or Vulgar Latin, and there may be a few alternations that have slipped
by. However, the majority of the active phonological processes in Romanian should be
represented.

### `romanian.phonix`

```text
import std.features

# 
# We add a feature for stress, which is important for many rules
#
feature stress

#
# We create our own symbol set, defining only Romanian phonemes
#

# Unstressed vowels
symbol a  [+syll -cons +son -hi +lo -fr -bk -stress]
symbol e  [+syll -cons +son -hi -lo +fr -bk -stress]
symbol o  [+syll -cons +son -hi -lo -fr +bk +ro -stress]
symbol @  [+syll -cons +son -hi -lo -fr -bk -stress]
symbol i  [+syll -cons +son +hi -lo +fr -bk -stress]
symbol u  [+syll -cons +son +hi -lo -fr +bk +ro -stress]
symbol 1  [+syll -cons +son +hi -lo -fr -bk -stress]

# Stress diacritic
symbol "'"  (diacritic) [+stress]

# Non-syllabic vocoids
symbol j  [-syll -cons +son +hi -lo +fr -bk -stress]
symbol w  [-syll -cons +son +hi -lo -fr +bk +ro -stress]

# Non-syllabic diacritic
symbol `  (diacritic) [-syll]

# Labials
symbol p  [+cons +ro -son]
symbol b  [+cons +ro -son +vc]
symbol f  [+cons +ro -son +cont]
symbol v  [+cons +ro -son +cont +vc]
symbol m  [+cons +ro +son +nas]

# Dentals
symbol t  [+cons +ant -son]
symbol ts  [+cons +ant -son +dr]
symbol d  [+cons +ant -son +vc]
symbol dz  [+cons +ant -son +dr +vc]
symbol s  [+cons +cont -son +ant]
symbol z  [+cons +cont -son +ant +vc]
symbol n  [+cons +ant +son +nas]
symbol l  [+cons +ant +son +lat]
symbol r  [+cons +ant +son +cont]

# Palatals
symbol tS  [+cons -son -ant +dist +dr]
symbol dZ  [+cons -son -ant +dist +vc +dr]
symbol S  [+cons -son -ant +cont +dist]
symbol Z  [+cons -son -ant +cont +dist +vc]

# Velars
symbol k  [+cons -son +hi]
symbol g  [+cons -son +hi +vc]
symbol h  [+cons -son +hi +cont]

#
# Here we begin with the rules
#

# Reduce i/u to semivowels where appropriate
rule make-semivowels
[+hi +syll] => [-syll] / [+syll] _

# Stress all penult syllables. This rule illustrates two interesting
# techniques. First, it specifies a filter of [+syll], which means that the
# rule only "sees" [+syll] segments. Second, it uses an empty set of braces []
# to match "any segment".
rule stress-penult (filter=[+syll])
[] => [+stress] / _ [] $

# When the antepenult syllable is lexically stressed, remove stress on the
# penult syllable. 
rule stress-antepenult (filter=[+syll])
[+stress] => [-stress] / [+stress] _

# Break word-initial /e/
rule initial-iotacization
* => j / $ _ [+fr -hi -lo]

# Palatalize velars before front vowels
rule palatalize-velars
[+cons +hi] => [-ant +dist +dr *hi] / _ [+fr]

# Palatalize dental fricatives before high front vowels
rule palatalize-dentals
[+cons +ant +cont -son] => [-ant +dist] / _ [+hi +fr]

# Assimilate palatalization
rule assimilate-palatals
[+cons -son *ro] => [-ant +dist] / _ [-ant +dist]

# Affricate dental stops before /i/
rule affricate-dentals
[+cons +ant -son] => [+dr] / _ i

# Simplify /dz/
rule simplify-dz
dz => z

# Simplify /StS/ everywhere
rule simplify-StS
StS => St

# Change velar+/l/ to a palatalized velar
rule l-palatalize
l => j / [+cons +hi] _

# Raise stressed central vowels before /n/
rule prenasal-raising
[-hi -lo +stress] => [+hi] / _ n

# Centralize front non-high vowels after labials
rule postlabial-centralize
[-hi +fr] => [-fr] / [+ro] _

# Front central vowels when the next vowel is a front vowel
rule front-assimilation (filter=[-cons])
[-fr -bk -lo] => [+fr] / _ [+fr]

# Raise unstressed /o/
rule o-raising (filter=[+syll])
o => u / _ [+stress]

# Drop word-final /u/
rule drop-final-u
u => * / _ $

# Desyllabify word-final /i/
rule desyllabify-final-i
i => j / _ $

# Centralize unstressed /a/, except when /a/ is the first segment
rule centralize-a
a => @ / [] _

# Centralize /a/ in the 1pl verbal ending
rule centralize-1pl-a
a' => @' / _m $

# Break stressed mid vowels into semivowel + a when the next syllable contains
# a non-high vowel
rule breaking (filter=[+syll])
[-hi -lo +stress] * => [-syll -stress] a' / _ [-hi *ro]

# Assimilate /ea/ followed by /e/
rule assimilate-ea (filter=[-cons])
e`a' => e' * / _ e

# Assimilate /oa/ followed by /w/
rule assimilate-oa
o`a' => o' * / _ w

# Assimilate semivowels after a palatal
rule assimilate-postpalatal-semivowel
[-syll +fr] => * / [+dr +dist] _

# Assimilate consecutive semivowels of the same frontness
rule assimilate-consecutive-semivowel
[-syll $fr] => * / [-syll $fr] _

# Assimilate coronal sonorants before /j/
rule assimilate-sonorants
[+cons +ant +son *cont] => * / _ j

# Drop non-syllabic central vowels
rule drop-central-vocoids
[-fr -bk -syll] => *
```

### Input and output

You can generate the output file with the following command line:

```text
phonix romanian.phonix -i romanian.input -o romanian.output
```

The following table shows the input and the generated output together with the output form
in Romanian orthography.

| Input | Output | Orthography |
|----|----|----|
| `vedu` | `v@'d` | văd |
| `vedi` | `ve'zj` | vezi |
| `vede` | `ve'de` | vede |
| `vedemu` | `vede'm` | vedem |
| `vedeti` | `vede'tsj` | vedeţi |
| `vedu` | `v@'d` | văd |
| `veda` | `va'd@` | vadă |
| `vezutu` | `v@zu't` | văzut |
| `venu` | `vi'n` | vin |
| `veni` | `vi'j` | vii |
| `vene` | `vi'ne` | vine |
| `venimu` | `veni'm` | venim |
| `veniti` | `veni'tsj` | veniţi |
| `venu` | `vi'n` | vin |
| `vena` | `vi'n@` | vină |
| `venitu` | `veni't` | venit |
| `esu` | `je's` | ies |
| `esi` | `je'Sj` | ieşi |
| `ese` | `je'se` | iese |
| `esimu` | `jeSi'm` | ieşim |
| `esiti` | `jeSi'tsj` | ieşiţi |
| `esu` | `je's` | ies |
| `esa` | `ja's@` | iasă |
| `esitu` | `jeSi't` | ieşit |
| `potu` | `po't` | pot |
| `poti` | `po'tsj` | poţi |
| `pote` | `` po`a'te `` | poate |
| `potemu` | `pute'm` | putem |
| `poteti` | `pute'tsj` | puteţi |
| `potu` | `po't` | pot |
| `pota` | `` po`a't@ `` | poată |
| `potutu` | `putu't` | putut |
| `keru` | `tSe'r` | cer |
| `keri` | `tSe'rj` | ceri |
| `kere` | `tSe're` | cere |
| `ke'remu` | `tSe'rem` | cerem |
| `ke'reti` | `tSe'retsj` | cereţi |
| `keru` | `tSe'r` | cer |
| `kera` | `tSa'r@` | ceară |
| `kerutu` | `tSeru't` | cerut |
| `portu` | `po'rt` | port |
| `porti` | `po'rtsj` | porţi |
| `porta` | `` po`a'rt@ `` | poartă |
| `portamu` | `purt@'m` | purtăm |
| `portati` | `purta'tsj` | purtaţi |
| `porta` | `` po`a'rt@ `` | poartă |
| `porte` | `` po`a'rte `` | poarte |
| `portatu` | `purta't` | purtat |
| `freku` | `fre'k` | frec |
| `freki` | `fre'tS` | freci |
| `freka` | `` fre`a'k@ `` | freacă |
| `frekamu` | `frek@'m` | frecăm |
| `frekati` | `freka'tsj` | frecaţi |
| `freka` | `` fre`a'k@ `` | freacă |
| `freke` | `fre'tSe` | frece |
| `klemu` | `kje'm` | chem |
| `klemi` | `kje'mj` | chemi |
| `klema` | `kja'm@` | cheamă |
| `klemamu` | `kjem@'m` | chemăm |
| `klemati` | `kjema'tsj` | chemaţi |
| `klema` | `kja'm@` | cheamă |
| `kleme` | `kja'm@` | cheamă \[Note that this is the regular outcome of the sound changes, but this form (the 3rd person subjunctive) has been analogically restored to ’cheme’ in the standard language.\] |
| `kalu` | `ka'l` | cal |
| `kali` | `ka'j` | cai |
| `udu` | `u'd` | ud |
| `uda` | `u'd@` | udă |
| `ude` | `u'de` | ude |
| `udi` | `u'zj` | uzi |
| `pro'spetu` | `` pro`a'sp@t `` | proaspăt |
| `pro'speta` | `` pro`a'sp@t@ `` | proaspătă |
| `pro'speti` | `` pro`a'spetsj `` | proaspeţi |
| `pro'spete` | `` pro`a'spete `` | proaspete |
| `osu` | `o's` | os |
| `ose` | `` o`a'se `` | oase |
| `oie` | `` o`a'je `` | oaie |
| `oi` | `oj` | oi |
| `ou` | `ow` | ou |
| `oue` | `o'w@` | ouă |
| `peske` | `pe'Ste` | peşte |
| `peski` | `pe'Stj` | peşti |
| `oklu` | `o'kj` | ochi |
| `okli` | `o'kj` | ochi |
| `klaru` | `kja'r` | chiar |
