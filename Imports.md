# Imports

You can include Phonix files from other Phonix files using the `import` command. There are
also several built-in resources that you can use, which are covered in this section.

## Importing files

You may import one Phonix file into another with the following declaration:

```text
import filename
```

The filename given to the import command follows the same rules as other Phonix strings,
which means that you need to quote it if it contains certain characters that have special
meaning for Phonix. For details, see [Strings](Strings). Examples:

```text
import other-phonology.phonix
import "/home/linguist/latin.phonix"
import "C:\greek.phonix"
```

If the file name that you give after `import` is not an absolute path, Phonix looks for
the file you imported in the following places:

1.  In the current directory.

2.  In the same directory as the Phonix file currently being parsed (if that directory is
    different from the current directory).

3.  In a named resource.

The named resources that Phonix looks for are special "filenames" that represent built-in
feature or symbol sets meant to simplify common linguistic tasks. The following sections
describe these resources.

## `std.features`

The standard feature set contains the commonly used features that you probably learned
about in your introductory phonology class. You include the standard feature set by
writing `import std.features`. All of the features in the standard set are binary features
given in their abbreviated forms. The features are gathered into a feature tree following
this naming convention: leaf features are written in lower case, node features are written
in initial caps, and the `ROOT` feature is written in all caps. The tree has the following
structure:

```text
+ROOT
    +Place
        +Labial
            -ro
        +Coronal
            -ant
            -dist
        +Dorsal
            -hi
            -lo
            -bk
            -fr
    +Glottal
        -vc
        -sg
        -cg
    +Manner
        -cont
        -nas
        -str
        -lat
        -dr
        +Class
            -cons
            -syll
            -son
```

The `std.features` file itself looks like this:

```text
# Segment classes
feature cons    # consonantal
feature son     # sonorant
feature syll    # syllabic
feature Class (type=node children=cons,son,syll)

# Glottal features
feature vc      # voice
feature sg      # spread glottis
feature cg      # constricted glottis
feature Glottal (type=node children=vc,sg,cg)

# Manner of articulation
feature cont    # continuant
feature nas     # nasal
feature str     # strident
feature lat     # lateral
feature dr      # delayed-release
feature Manner (type=node children=cont,nas,str,lat,dr,Class)

# Labial features
feature ro      # round
feature Labial (type=node children=ro)

# Coronal features
feature ant     # anterior
feature dist    # distributed
feature Coronal (type=node children=ant,dist)

# Dorsal features
feature hi      # high
feature lo      # low
feature bk      # back
feature fr      # front
feature Dorsal (type=node children=hi,lo,bk,fr)

# The Place node governs all place-of-articulation features
feature Place (type=node children=Labial,Coronal,Dorsal)

# The ROOT node governs all features
feature ROOT (type=node children=Place,Glottal,Manner,Class)
```

## `std.symbols`

The standard symbol set contains over 80 phonetic symbols that you can use for input and
output. In order to use the standard symbol set, you have to first import the standard
feature set `std.features`, since the standard symbols depend on the features defined in
that set. You include the standard symbols by writing `import std.symbols`. The standard
symbol set uses only 7-bit ASCII characters and is based on the X-SAMPA IPA encoding.

```text
### CONSONANTS ###

## Obstruents ##

# Labial #

symbol p   [+cons -son -cont -vc -ro]
symbol p\  [+cons -son +cont -str -vc -ro]
symbol f   [+cons -son +cont +str -vc -ro]
symbol b   [+cons -son -cont +vc -ro]
symbol B   [+cons -son +cont -str +vc -ro]
symbol v   [+cons -son +cont +str +vc -ro]

# Dental #

symbol T   [+cons -son +cont -str -vc +ant +dist]
symbol D   [+cons -son +cont -str +vc +ant +dist]

# Alveolar #

symbol t   [+cons -son -cont -vc +ant -dist]
symbol s   [+cons -son +cont +str -vc +ant -dist]
symbol d   [+cons -son -cont +vc +ant -dist]
symbol z   [+cons -son +cont +str +vc +ant -dist]

# Palatal #

symbol c   [+cons -son -cont -vc -ant +dist]
symbol C   [+cons -son +cont -str -vc -ant +dist]
symbol S   [+cons -son +cont +str -vc -ant +dist]
symbol J\  [+cons -son -cont +vc -ant +dist]
symbol j\  [+cons -son +cont -str +vc -ant +dist]
symbol Z   [+cons -son +cont +str +vc -ant +dist]

# Retroflex #

symbol t`  [+cons -son -cont -vc -ant -dist]
symbol s`  [+cons -son +cont +str -vc -ant -dist]
symbol d`  [+cons -son -cont +vc -ant -dist]
symbol z`  [+cons -son +cont +str +vc -ant -dist]

# Velar #

symbol k   [+cons -son -cont -vc +bk -lo +hi]
symbol x   [+cons -son +cont -str -vc +bk -lo +hi]
symbol g   [+cons -son -cont +vc +bk -lo +hi]
symbol G   [+cons -son +cont -str +vc +bk -lo +hi]

# Uvular #

symbol q   [+cons -son -cont -vc +bk -lo -hi]
symbol X   [+cons -son +cont -str -vc +bk -lo -hi]
symbol G\  [+cons -son -cont +vc +bk -lo -hi]
symbol R   [+cons -son +cont -str +vc +bk -lo -hi]

# Pharyngeal #

symbol X\  [+cons -son +cont -str -vc +bk +lo -hi]
symbol ?\  [+cons -son +cont -str +vc +bk +lo -hi]

# Glottal #

symbol ?   [+cons -son -cont -vc]
symbol h   [+cons -son +cont -str -vc]
symbol h\  [+cons -son +cont -str +vc]

## Sonorants ##

# Labial #

symbol m   [+cons +son -cont +nas -lat -ro]
symbol B\  [+cons +son +cont -nas -lat -ro]

# Alveolar #

symbol n   [+cons +son -cont +nas -lat +ant -dist]
symbol l   [+cons +son -cont -nas +lat +ant -dist]
symbol 4   [+cons +son -cont -nas -lat +ant -dist]
symbol r   [+cons +son +cont -nas -lat +ant -dist]
symbol r\  [-cons +son +cont -nas -lat +ant -dist]

# Retroflex #

symbol n`  [+cons +son -cont +nas -lat -ant -dist]
symbol l`  [+cons +son -cont -nas +lat -ant -dist]

# Postalveolar #

symbol J   [+cons +son -cont +nas -lat -ant +dist]
symbol L   [+cons +son -cont -nas +lat -ant +dist]

# Velar #

symbol N   [+cons +son -cont +nas -lat +bk -lo +hi]
symbol L\  [+cons +son -cont -nas +lat +bk -lo +hi]

# Uvular #

symbol N\  [+cons +son -cont +nas -lat +bk -lo -hi]
symbol R\  [+cons +son +cont -nas -lat +bk -lo -hi]

### Vocoids ###

## Vowels ##

# High tense #

symbol i   [-cons +son +syll +fr -bk +hi -lo +str]
symbol y   [-cons +son +syll +fr -bk +hi -lo +ro +str]
symbol 1   [-cons +son +syll -fr -bk +hi -lo +str]
symbol }   [-cons +son +syll -fr -bk +hi -lo +ro +str]
symbol M   [-cons +son +syll -fr +bk +hi -lo +str]
symbol u   [-cons +son +syll -fr +bk +hi -lo +ro +str]

# High lax #

symbol I   [-cons +son +syll +fr -bk +hi -lo -str]
symbol Y   [-cons +son +syll +fr -bk +hi -lo +ro -str]
symbol I\  [-cons +son +syll -fr -bk +hi -lo -str]
symbol U\  [-cons +son +syll -fr -bk +hi -lo +ro -str]
symbol U   [-cons +son +syll -fr +bk +hi -lo +ro -str]

# High mid #

symbol e   [-cons +son +syll +fr -bk -hi -lo +str]
symbol 2   [-cons +son +syll +fr -bk -hi -lo +ro +str]
symbol @\  [-cons +son +syll -fr -bk -hi -lo +str]
symbol 8   [-cons +son +syll -fr -bk -hi -lo +ro +str]
symbol 7   [-cons +son +syll -fr +bk -hi -lo +str]
symbol o   [-cons +son +syll -fr +bk -hi -lo +ro +str]

# Schwa #

symbol @   [-cons +son +syll -fr -bk -hi -lo -str]

# Open mid #

symbol E   [-cons +son +syll +fr -bk -hi -lo -str]
symbol 9   [-cons +son +syll +fr -bk -hi -lo +ro -str]
# Omitted: /3/, which is identical, feature-wise to /@/
symbol 3\  [-cons +son +syll -fr -bk -hi -lo +ro -str]
symbol V   [-cons +son +syll -fr +bk -hi -lo -str]
symbol O   [-cons +son +syll -fr +bk -hi -lo +ro -str]

# Open lax #

symbol {   [-cons +son +syll -fr -bk -hi +lo -str]
symbol 6   [-cons +son +syll -fr +bk -hi +lo -str]

# Open #

symbol a   [-cons +son +syll -fr -bk -hi +lo +str]
symbol &   [-cons +son +syll -fr -bk -hi +lo +ro +str]
symbol A   [-cons +son +syll -fr +bk -hi +lo +str]
symbol Q   [-cons +son +syll -fr +bk -hi +lo +ro +str]

## Semivowels ##

symbol j   [-cons +son -syll +fr -bk +hi -lo +str]
symbol H   [-cons +son -syll +fr -bk +hi -lo +ro +str]
symbol w   [-cons +son -syll -fr +bk +hi -lo +ro +str]
```

## `std.symbols.diacritics`

The standard diacritic set includes diacritics intended for use with `std.symbols`. These
diacritics are 7-bit ASCII characters based on the X-SAMPA IPA encoding.

```text
## Consonant place modifiers ##

# Labialized
symbol '_w'    (diacritic) [-ro]

# Linguolabial
symbol '_N'    (diacritic) [-ro +ant]

# Dental
symbol '_d'    (diacritic) [+ant +dist]

# Palatalized
symbol '_j'    (diacritic) [-ant +dist]

# Velarized
symbol '_G'    (diacritic) [+bk +hi]

# Pharyngealized
symbol '_?\'   (diacritic) [+bk +lo]

## Vocoid modifiers ##

# Advanced
symbol '_+'    (diacritic) [+fr]

# Retracted
symbol '_-'    (diacritic) [+bk]

# Lowered
symbol '_o'    (diacritic) [+lo]

# Raised
symbol '_r'    (diacritic) [+hi]

# Centralized
symbol '_"'    (diacritic) [-hi -lo -fr -bk]

## Manner modifiers ##

# Voiceless
symbol '_0'    (diacritic) [-vc]

# Voiced
symbol '_v'    (diacritic) [+vc]

# Syllabic
symbol '='     (diacritic) [+syll]

# Non-syllabic
symbol '_^'    (diacritic) [-syll]

# Nasalized
symbol ~       (diacritic) [+nas]
```

## `std.symbols.ipa`

The IPA symbol set contains the same notional symbols as `std.symbols`, but it uses IPA
Unicode characters instead of ASCII X-SAMPA. To use the IPA symbol set, write
`import std.features` and `import std.symbols.ipa` at the top of your file.

```text
### CONSONANTS ###

## Obstruents ##

# Labial #

symbol p   [+cons -son -cont -vc -ro]
symbol ɸ   [+cons -son +cont -str -vc -ro]
symbol f   [+cons -son +cont +str -vc -ro]
symbol b   [+cons -son -cont +vc -ro]
symbol β   [+cons -son +cont -str +vc -ro]
symbol v   [+cons -son +cont +str +vc -ro]

# Dental #

symbol θ   [+cons -son +cont -str -vc +ant +dist]
symbol ð   [+cons -son +cont -str +vc +ant +dist]

# Alveolar #

symbol t   [+cons -son -cont -vc +ant -dist]
symbol s   [+cons -son +cont +str -vc +ant -dist]
symbol d   [+cons -son -cont +vc +ant -dist]
symbol z   [+cons -son +cont +str +vc +ant -dist]

# Palatal #

symbol c   [+cons -son -cont -vc -ant +dist]
symbol ç   [+cons -son +cont -str -vc -ant +dist]
symbol ʃ   [+cons -son +cont +str -vc -ant +dist]
symbol ɟ   [+cons -son -cont +vc -ant +dist]
symbol ʝ   [+cons -son +cont -str +vc -ant +dist]
symbol ʒ   [+cons -son +cont +str +vc -ant +dist]

# Retroflex #

symbol ʈ   [+cons -son -cont -vc -ant -dist]
symbol ʂ   [+cons -son +cont +str -vc -ant -dist]
symbol ɖ   [+cons -son -cont +vc -ant -dist]
symbol ʐ   [+cons -son +cont +str +vc -ant -dist]

# Velar #

symbol k   [+cons -son -cont -vc +bk -lo +hi]
symbol x   [+cons -son +cont -str -vc +bk -lo +hi]
symbol g   [+cons -son -cont +vc +bk -lo +hi]
symbol ɣ   [+cons -son +cont -str +vc +bk -lo +hi]

# Uvular #

symbol q   [+cons -son -cont -vc +bk -lo -hi]
symbol χ   [+cons -son +cont -str -vc +bk -lo -hi]
symbol ɢ   [+cons -son -cont +vc +bk -lo -hi]
symbol ʁ   [+cons -son +cont -str +vc +bk -lo -hi]

# Pharyngeal #

symbol ħ   [+cons -son +cont -str -vc +bk +lo -hi]
symbol ʕ   [+cons -son +cont -str +vc +bk +lo -hi]

# Glottal #

symbol ʔ   [+cons -son -cont -vc]
symbol h   [+cons -son +cont -str -vc]
symbol ɦ   [+cons -son +cont -str +vc]

## Sonorants ##

# Labial #

symbol m   [+cons +son -cont +nas -lat -ro]
symbol ʙ   [+cons +son +cont -nas -lat -ro]

# Alveolar #

symbol n   [+cons +son -cont +nas -lat +ant -dist]
symbol l   [+cons +son -cont -nas +lat +ant -dist]
symbol ɾ   [+cons +son -cont -nas -lat +ant -dist]
symbol r   [+cons +son +cont -nas -lat +ant -dist]
symbol ɹ   [-cons +son +cont -nas -lat +ant -dist]

# Retroflex #

symbol ɳ   [+cons +son -cont +nas -lat -ant -dist]
symbol ɭ   [+cons +son -cont -nas +lat -ant -dist]

# Postalveolar #

symbol ɲ   [+cons +son -cont +nas -lat -ant +dist]
symbol ʎ   [+cons +son -cont -nas +lat -ant +dist]

# Velar #

symbol ŋ   [+cons +son -cont +nas -lat +bk -lo +hi]
symbol ʟ   [+cons +son -cont -nas +lat +bk -lo +hi]

# Uvular #

symbol ɴ   [+cons +son -cont +nas -lat +bk -lo -hi]
symbol ʀ   [+cons +son +cont -nas -lat +bk -lo -hi]

### Vocoids ###

## Vowels ##

# High tense #

symbol i   [-cons +son +syll +fr -bk +hi -lo +str]
symbol y   [-cons +son +syll +fr -bk +hi -lo +ro +str]
symbol ɨ   [-cons +son +syll -fr -bk +hi -lo +str]
symbol ʉ   [-cons +son +syll -fr -bk +hi -lo +ro +str]
symbol ɯ   [-cons +son +syll -fr +bk +hi -lo +str]
symbol u   [-cons +son +syll -fr +bk +hi -lo +ro +str]

# High lax #

symbol ɪ   [-cons +son +syll +fr -bk +hi -lo -str]
symbol ʏ   [-cons +son +syll +fr -bk +hi -lo +ro -str]
symbol ᵻ   [-cons +son +syll -fr -bk +hi -lo -str]
symbol ᵿ   [-cons +son +syll -fr -bk +hi -lo +ro -str]
symbol ʊ   [-cons +son +syll -fr +bk +hi -lo +ro -str]

# High mid #

symbol e   [-cons +son +syll +fr -bk -hi -lo +str]
symbol ø   [-cons +son +syll +fr -bk -hi -lo +ro +str]
symbol ɘ   [-cons +son +syll -fr -bk -hi -lo +str]
symbol ɵ   [-cons +son +syll -fr -bk -hi -lo +ro +str]
symbol ɤ   [-cons +son +syll -fr +bk -hi -lo +str]
symbol o   [-cons +son +syll -fr +bk -hi -lo +ro +str]

# Schwa #

symbol ə   [-cons +son +syll -fr -bk -hi -lo -str]

# Open mid #

symbol ɛ   [-cons +son +syll +fr -bk -hi -lo -str]
symbol œ   [-cons +son +syll +fr -bk -hi -lo +ro -str]
# Omitted: /ɜ/, which is identical, feature-wise to /ə/
symbol ɞ   [-cons +son +syll -fr -bk -hi -lo +ro -str]
symbol ʌ   [-cons +son +syll -fr +bk -hi -lo -str]
symbol ɔ   [-cons +son +syll -fr +bk -hi -lo +ro -str]

# Open lax #

symbol æ   [-cons +son +syll -fr -bk -hi +lo -str]
symbol ɐ   [-cons +son +syll -fr +bk -hi +lo -str]

# Open #

symbol a   [-cons +son +syll -fr -bk -hi +lo +str]
symbol ɶ   [-cons +son +syll -fr -bk -hi +lo +ro +str]
symbol ɑ   [-cons +son +syll -fr +bk -hi +lo +str]
symbol ɒ   [-cons +son +syll -fr +bk -hi +lo +ro +str]

## Semivowels ##

symbol j   [-cons +son -syll +fr -bk +hi -lo +str]
symbol ɥ   [-cons +son -syll +fr -bk +hi -lo +ro +str]
symbol w   [-cons +son -syll -fr +bk +hi -lo +ro +str]
```

## `std.symbols.ipa.diacritics`

This set contains IPA diacritics for use with `std.symbols.ipa`. The diacritics contained
here are the same as those in `std.symbols.diacritics`, but rendered in IPA Unicode.

```text
## Consonant place modifiers ##

# Labialized
symbol ʷ       (diacritic) [-ro]

# Linguolabial
symbol ̼        (diacritic) [-ro +ant]

# Dental
symbol ̪        (diacritic) [+ant +dist]

# Palatalized
symbol ʲ       (diacritic) [-ant +dist]

# Velarized
symbol ̴        (diacritic) [+bk +hi]

# Pharyngealized
symbol ˤ       (diacritic) [+bk +lo]

## Vocoid modifiers ##

# Advanced
symbol ̟        (diacritic) [+fr]

# Retracted
symbol ̠        (diacritic) [+bk]

# Lowered
symbol ̞        (diacritic) [+lo]

# Raised
symbol ̝        (diacritic) [+hi]

# Centralized
symbol ̈        (diacritic) [-hi -lo -fr -bk]

## Manner modifiers ##

# Voiceless
symbol ̥        (diacritic) [-vc]

# Voiced
symbol ̬        (diacritic) [+vc]

# Syllabic
symbol ̩        (diacritic) [+syll]

# Non-syllabic
symbol ̯        (diacritic) [-syll]

# Nasalized
symbol ̃        (diacritic) [+nas]
```
