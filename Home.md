# Blockathon 2017 wiki 
Van team Ministerie van Creativiteit, united experts!

## Het programma
VenJ Blockathon 2017 ‘in beslag door blockchain’

Het ministerie van Veiligheid en Justitie (VenJ) nodigt teams van creatieve specialisten uit mee te doen aan de VenJ Blockathon 2017 op 22 en 23 september 2017.

Blockathon
De Blockathon is een wedstrijd voor (externe) specialistische teams die twee dagen lang aan de slag gaan met het bedenken van een slimme oplossing voor een vraagstuk. VenJ heeft innovatie en kwaliteitsverbetering hoog in het vaandel staan en wil met deze wedstrijd beide doelstellingen verbinden. Vorig jaar organiseerde VenJ al de succesvolle VenJ Appathon 2016 ‘van woord naar geluid’.

Waar is mijn auto?
In augustus 2016 bracht de Nationale Ombudsman het rapport ‘Waar is mijn auto?’ uit. Daarin kwam onder andere naar voren dat er een registratiesysteem ontbreekt waarin het beslagproces van begin tot eind gevolgd kan worden door betrokkenen. Daardoor kan het onduidelijk zijn waar een voorwerp is; vanaf het moment van inbeslagname tot en met het uitvoeren van de eindbeslissing. Daarnaast is de informatieverstrekking naar de burger toe vaak onvoldoende en is er ruimte voor verbetering voor de rechtsbescherming.

De uitdaging
De Blockathon 2017 gaat over de mogelijkheden om met de radicale innovatie blockchain een oplossing te bieden voor de problemen die er nu zijn bij het inbeslagnameproces. Teams worden uitgedaagd een blockchain te ontwerpen die zoveel mogelijk administratieve lasten van alle procespartners vermindert en de informatiepositie en de rechtsbescherming van burgers verbetert.

Spelregels en Aanmelden
Teams kunnen zich vanaf 1 september aanmelden. Aan het deelnemen van deze Blockathon zijn een aantal spelregels  verbonden. Daarin kun je ook lezen hoe de aanmelding in zijn werk gaat. Nota bene: als je je aanmeldt, betekent dat tegelijkertijd dat je akkoord bent met die spelregels.

Locatie en tijden
Vanaf vrijdag 22 september 8.00 uur is het mogelijk om je als deelnemer te installeren. De VenJ Blockathon 2017 wordt die vrijdag om 09.00 uur officieel geopend door minister Blok. Zaterdagmiddag 23 september rond 16.45 maakt de juryvoorzitter bekend welke blockchain het meest tegemoet komt aan de eisen en verwachtingen van de jury. En dit alles gebeurt in de Fokker Terminal aan de Binckhorstlaan 249 in Den Haag.

## Wat de andere teams deden, gebruikten
* [Kryha Tech BigChainDB](https://github.com/bigchaindb)
* [Het project van Cap Gemini](https://github.com/bartroozendaal/CapgeminiBlockathon)

De Winnaars
* LegalThings One - Geen sources gevonden
* Milvum - Geen sources gevonden
* CGI - Geen sources gevonden

## Onze oplossing van het Ministerie van Creativiteit
## Omschrijving
Dit project is een basis implementatie van een blockchain oplossing. 

## Werking
Het basis principe van de blockchain is dat een volgend bericht een onderdeel van het laatst opgenomen bericht op zich neemt. Hierdoor kan je, door het volgen van deze onderdelen in een bericht de hele chain teruglopen tot het originele bericht. Dit originele bericht het ook wel het genesis bericht. Op het moment is er veel te doen om blockchains, vanwege het gebruik van blockchain in cryptocurrencies. 

In dit project tracht Montelbaan een blockchain implementatie te doen. De blockchain is slechts een onderdeel van cryptocurrencies maar sommige technieken nemen we over.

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


