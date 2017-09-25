## Onze oplossing van het Ministerie van Creativiteit
De applicatie Confisque presenteert zich als mobiele app aan de gebruiker. Een Tweetal blockchains vormen de basis: voor registratie van objecten en eentje voor attributen. De attributen (feiten) vormen invoer voor een expert systeem dat als blockhainbutler de gebruikers (iedereen in verschillende rollen, ook de burger) bedient met informatie over het proces en noodzakelijke acties. De uitkomsten van het systeem zijn op zich weer als attributen in de chain op te nemen. Om de privacy van betrokkenen te beschermen is het gebruik van polymorfe pseudoniemen voorzien.

Voor meer informatie neem contact op met [Montelbaan](www.montelbaan.nl) of 1 van de andere teamleden.

## Omschrijving
Dit project is een basis implementatie van een blockchain. We hebben naar verschillende implementaties gekeken. Het expert systeem is gebaseerd op een inferentie engine met backwardchaining.

## Werking
Het basis principe van de blockchain is dat een volgend bericht een onderdeel van het laatst opgenomen bericht op zich neemt. Hierdoor kan je, door het volgen van deze onderdelen in een bericht de hele chain teruglopen tot het originele bericht. Dit originele bericht het ook wel het genesis bericht. Op het moment is er veel te doen om blockchains, vanwege het gebruik van blockchain in cryptocurrencies. 

### Block structuur
Een bericht kan vertaald worden naar een 'block' met gegevens. Deze implementatie gebruikt voor de block met gegevens een index, timestamp, data, hash en previous hash.

![](doc/blockchain-basis-v01.png)

```python
class Block:
    def __init__(self, index, data, previous_hash):
        self.index = index
        self.data = data
        self.timestamp = date.datetime.now()
        self.previous_hash = previous_hash
        self.hash = self.hash_block()
```

### Block hashing
Ieder block dient gehashed te worden, waardoor de block vast ligt in een hash die als input dient voor het volgende block.

```python
    def hash_block(self):
        sha = hasher.sha256()
        sha.update(str(self.index) + str(self.timestamp) + str(self.data) + str(self.previous_hash))
        return sha.hexdigest()
```

### Opslag blocks
Het systeem slaat de blocks op d.m.v. serialization van objecten naar file's. De centrale opslag bevind zich in /usr/local/blockathon map. Elk block krijgt als benaming van zijn eigen block zijn eigen hashwaarde mee. 

```python
def writer(Block):
    block_hash = Block.hash_block()

    print 'Writing block...%s' % (block_hash)
    pickle.dump(Block, open("/usr/local/blockathon/%s" % (block_hash), "wb"))
```

### Duplicatie problemen
Het systeem werkt soms zo snel achter (lees:door elkaar) dat er 2 blocks met dezelfde previous hash wordt aangemaakt. Hierdoor krijgt je een splitsing van de blockchain. Dit is niet wenselijk daarom doen we een validatie op de langste chain en kiezen we die als de main chain. De kleinere takken van deze chainn worden automatisch verwijderd.

```python
    while (previous_hash != '0'):
        block = read_chain.single_block(previous_hash)
        hash_list.append(block.get_hash())
        previous_hash = block.get_previous_hash()

    if hash in hash_list:
        return True
    else:
        return False
```
