Steps to populate a base inventory:

1. Extract all distinct lemmas (and any available short defs) from 
    1. Lewis & Short Lexicon (via Alpheios index)
    1. Perseus hib_lemmas table
    1. Philologic DB 
    1. Latin Language Toolkit DB

1. Normalize lemmas to:
    1. strip vowel length (Question: do we want only to strip vowel length or all accents?)
    1. retain case
    1. strip hyphens ? (Question: I don't actually know if the hyphens need to be stripped or if there is something more subtle going on with them. I think Helma was going to be looking at these)

1. Submit each lemma to morpheus as a check to see if it parsed ?  We know Morpheus is not a definitive authority here so I'm not sure whether we want to do this at this point. 
